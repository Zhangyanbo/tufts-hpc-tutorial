# Deployment, file transfer, environments, and storage

Everything here assumes preflight passed and `HPC_HOST` is loaded from
`~/.config/tufts-hpc/config`.

## 1. Where things go on the cluster

| Location | Quota | Use for |
|---|---|---|
| Home `/cluster/home/$USER` | 30GB **hard** limit | code, small configs, job scripts |
| Research `/cluster/tufts/<lab>/$USER` (`$HPC_RESEARCH_DIR`) | ≥50GB, expandable | conda envs, datasets, large results |

- If `HPC_RESEARCH_DIR` is empty in the config, the user has no lab storage —
  warn them before writing anything large, and suggest emailing
  tts-research@tufts.edu to request it.
- Home filling up is the #1 silent failure: writes get blocked cluster-wide for
  the user. Check `quota -s` before and after large installs or transfers.
- Cache cleanup (re-downloadable, so safe — but not free): `rm -rf ~/.cache/pip`,
  `conda clean --all -y`. Treat `~/.cache/uv` with more care: it typically holds
  multi-GB PyTorch builds that turn every later `uv sync` into a seconds-long
  cache hit instead of a fresh multi-GB fetch (§3, "check what the cluster
  already has"). Only clear it when quota actually forces you to, and prefer
  `uv cache prune` (drops unreachable entries) over `rm -rf`. Bulk deletes of big
  trees are heavy IO — run them on a compute node (see SKILL.md red line #1).
- Per-project remote roots: record each project's remote path in that project's
  CLAUDE.md the first time you deploy it. Note that local and remote directory
  names may differ (e.g. a local `deploy/` staging dir maps onto the remote
  project root) — never assume a 1:1 path mirror; check before scp'ing.

## 2. Deployment — the dependency-chain rule

The most common deployment failure: the SLURM script imports local modules whose
updated versions were never copied. The job then crashes within seconds, wasting
a queue wait. Before any submission:

1. List every source file the entry script transitively uses (imports, `source`d
   shell configs, data files read at startup).
2. Diff against what's on the cluster — at minimum, check which of those files
   have local modifications since the last deploy.
3. Transfer them **all**, then spot-check that the remote copy really changed:
   ```bash
   ssh "$HPC_HOST" "grep -n '<some string unique to the new version>' <remote>/src/foo.py"
   ```

### Transfer commands

`rsync` is preferred (incremental, resumable, preserves structure):

```bash
# Upload a project (note trailing slashes; --exclude keeps junk off the cluster)
rsync -azP --exclude '.git' --exclude '.venv' --exclude '__pycache__' \
    ./project/ "$HPC_HOST":~/research/project/

# Download results (mkdir -p first; verify the count afterwards — see below)
mkdir -p ./results
rsync -azP "$HPC_HOST":~/research/project/results/ ./results/
ls ./results | wc -l
```

Two rsync pitfalls when **downloading**: (1) rsync does not create a missing
*parent* directory on the local side — it transfers nothing and may still exit
0, so `mkdir -p` the destination first (`--mkpath` does the same but only exists
in rsync ≥ 3.2.3; some clients, e.g. macOS's bundled openrsync, lack it — `mkdir
-p` works everywhere); (2) an empty pull is easy to overlook, especially when
rsync's output is being filtered to hide ssh banner noise — always confirm with a
count (`ls <dst> | wc -l`, or `find <dst> -type f | wc -l`) rather than trusting a
clean exit.

`scp` is fine for a handful of files. Avoid OnDemand upload for automation
(browser-based, 976MB single-file limit). For very large datasets (>10GB),
suggest Globus to the user rather than tying up a login node for hours.

## 3. Python environments

### uv projects (pyproject.toml + uv.lock)

- **`pyproject.toml` and `uv.lock` are an atomic pair — always transfer both.**
  After changing dependencies: run `uv lock` locally *first*, then scp both files
  together, then run `uv sync` on the cluster. A missing `uv.lock` makes
  `uv sync` silently fail to install new packages.
- Never use `.venv/bin/pip install` on a uv project — it bypasses the lockfile.
- Run `uv sync` **on a compute node**, not the login node, and **never inside an
  array job** — hundreds of concurrent syncs each downloading packages will blow
  the storage quota instantly. Sync once, before submitting.
- **Before a first sync, check what the cluster already has — and pin to it.**
  The dominant cost of a fresh sync is PyTorch, and it is usually already on the
  cluster from earlier work; the slow part is materializing a multi-GB package
  into a new `.venv`, not only downloading it. Look before installing:
  ```bash
  ssh "$HPC_HOST" 'ls ~/.cache/uv/wheels-v*/pypi/torch/ 2>/dev/null; echo ---; \
      for v in ~/*/.venv ~/research/*/.venv; do [ -d "$v" ] && \
      echo "$v: $(ls $v/lib/python*/site-packages 2>/dev/null | grep -i "^torch-.*dist-info")"; done'
  ```
  The uv wheel cache lists cached torch builds by version + Python ABI +
  platform (e.g. `2.11.0-cp311-cp311-manylinux_2_28_x86_64`); other projects'
  `.venv`s show which versions have already worked on this cluster.
  - If the project does **not** pin torch, pin it (in `pyproject.toml`, then
    `uv lock` locally, then transfer both files) to a version that is already
    cached — matching the Python minor version too, since the cache key
    includes it. Chasing the newest release forces a fresh multi-GB fetch for
    no benefit; a recent-enough cached build installs from cache in seconds.
    If the project already pins a specific torch, respect that pin — this is
    about choosing defaults, not overriding requirements.
  - "Reuse" means letting `uv sync` hit the cache. Never point a project at
    another project's `.venv`, or copy one over.
  - For conda/module-based workflows the cluster also ships prebuilt stacks
    (`module avail pytorch` → e.g. `pytorch/2.8.0-cuda12.9-cudnn9`) and the
    user's existing conda envs (`conda env list`) — a uv `.venv` cannot consume
    those, but a non-uv project can.
  - For CPU-only jobs (e.g. a CPU array on `batch`) a CPU-only torch build is
    far smaller and installs faster — in `pyproject.toml`:
    ```toml
    [[tool.uv.index]]
    name = "pytorch-cpu"
    url = "https://download.pytorch.org/whl/cpu"
    explicit = true

    [tool.uv.sources]
    torch = { index = "pytorch-cpu" }
    ```
    Caveat: if a CUDA build is already cached, reusing it beats downloading a
    CPU build fresh.
- **A first-time sync is slow — submit it as a batch job, don't run it inline.**
  Materializing a fresh env with `torch` and friends is a multi-GB download plus
  unpack that takes several minutes — longer than a typical command timeout
  (~2 min). Wrap it in a small `sbatch` job, then poll like any other job:
  ```bash
  ssh "$HPC_HOST" 'cd ~/research/project && sbatch -p batch -t 0-1:00:00 -c 2 --mem=8G \
      -J uv-sync -o uv-sync-%j.out --wrap "module load miniforge/25.3.0 && uv sync"'
  # poll at ≥60s intervals until it leaves squeue, then check state + log:
  ssh "$HPC_HOST" 'sacct -X -n -o State -j <jobid>; tail -5 ~/research/project/uv-sync-<jobid>.out'
  ```
  This survives client-side timeouts and dropped connections, and leaves a log.
  The inline one-shot form is fine for quick re-syncs after a small dependency
  change (a cache hit finishes in seconds):
  ```bash
  ssh "$HPC_HOST" 'srun -p batch -t 0-0:30:00 -c 2 --mem=4G bash -c \
      "cd ~/research/project && module load miniforge/25.3.0 && uv sync"'
  ```
- **A killed local `ssh` does not necessarily kill the remote job.** If the
  client times out or disconnects mid-sync, the `srun`/`sbatch` work may keep
  running server-side and complete. Don't assume it failed: re-check
  (`squeue --me`; does `.venv/bin/python -c "import <key_pkg>"` work?) before
  re-running. `uv sync` is idempotent, so a redundant re-run is harmless — just
  wasteful.
- Compute nodes may lack outbound internet. If downloads time out there, fall
  back to running *only* the download/sync step on the login node (it is mostly
  network IO — keep it brief), or ask the user.
- In SLURM scripts, invoke `.venv/bin/python` directly instead of `uv run`
  (concurrent `uv run` calls bloat the cache).
- uv is not preinstalled; if absent, `pip install --user uv` (on a compute node
  if possible).

### Conda environments

- Load with `module load miniforge/25.3.0` (recommended) or
  `module load anaconda/2025.06.0`. **`module load python` does not exist.**
- Environments and package cache belong in research storage, per official docs:
  ```bash
  conda config --add envs_dirs "$HPC_RESEARCH_DIR/condaenv"
  conda config --add pkgs_dirs "$HPC_RESEARCH_DIR/condapkg"
  ```
  Conda envs in home are the classic way to blow the 30GB quota.
- Create/modify envs on a compute node. Prefer `conda install`; use pip only for
  packages conda lacks, and never mix them for the same package.

### Headless rendering

For MuJoCo / gym rendering on GPU-less or display-less nodes:
`export MUJOCO_GL=egl` in the job script.

## 4. Standard "run X on the HPC" sequence

1. Preflight (SKILL.md §0).
2. Decide the remote root (project CLAUDE.md > `HPC_DEFAULT_REMOTE_ROOT`).
3. rsync the project (with excludes), including the full dependency chain.
4. First deploy only: set up the environment on a compute node (uv sync / conda
   create — a first sync is slow, so submit it as a batch job and poll, see §3),
   then verify: `ssh "$HPC_HOST" '<remote>/.venv/bin/python -c "import <key_pkg>"'`.
5. Write/adjust the SLURM script → continue in [slurm.md](slurm.md).
6. After jobs finish: rsync results back, report outcomes honestly
   (COMPLETED/FAILED counts from `sacct`, not just "queue is empty").
