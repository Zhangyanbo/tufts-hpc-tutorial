# Deployment, file transfer, environments, and storage

Everything here assumes preflight passed and `QUEST_HOST` is loaded from
`~/.config/quest-hpc/config`.

## 1. Where things go on the cluster

| Location | Quota | Use for |
|---|---|---|
| Login home `/home/<netid>` | 80 GB, per-user | code, small configs, job scripts, ssh keys |
| Project allocation `/projects/<allocationID>` (`$QUEST_ALLOCATION_ROOT`) | Set per PI allocation (typically 1–2 TB); **shared by all allocation members** | conda/uv envs, datasets, checkpoints, results |
| `/scratch/<netid>` (`$QUEST_SCRATCH_ROOT`) | 5 TB, but **auto-purged** (files unmodified for ~30 days) | temporary large intermediate outputs only |

- If `QUEST_ALLOCATION_ROOT` is empty in the config, the user has no project
  allocation yet — warn them before writing anything large, and suggest they
  confirm allocation details with their PI or Northwestern Research Computing.
- Home filling up is a common silent failure. Keep conda/uv envs and large data
  out of `/home` — they belong in the project allocation.
- Never treat `/scratch` as durable: anything that must survive past the purge
  window (checkpoints, final results) belongs in the project allocation.
- Per-project remote roots: record each project's remote path in that project's
  CLAUDE.md the first time you deploy it. Local and remote directory names may
  differ — never assume a 1:1 path mirror; check before scp'ing.

## 2. Deployment — the dependency-chain rule

The most common deployment failure: the SLURM script imports local modules whose
updated versions were never copied. The job then crashes within seconds, wasting
a queue wait. Before any submission:

1. List every source file the entry script transitively uses (imports, sourced
   shell configs, data files read at startup).
2. Diff against what's on the cluster — at minimum, check which of those files
   have local modifications since the last deploy.
3. Transfer them **all**, then spot-check that the remote copy really changed:
   ```bash
   ssh "$QUEST_HOST" "grep -n '<some string unique to the new version>' <remote>/src/foo.py"
   ```

### Transfer commands

`rsync` is preferred (incremental, resumable, preserves structure):

```bash
# Upload a project (note trailing slashes; --exclude keeps junk off the cluster)
rsync -azP --exclude '.git' --exclude '.venv' --exclude '__pycache__' \
    ./project/ "$QUEST_HOST":"$QUEST_ALLOCATION_ROOT"/project/

# Download results (mkdir -p first; verify the count afterwards — see below)
mkdir -p ./results
rsync -azP "$QUEST_HOST":"$QUEST_ALLOCATION_ROOT"/project/results/ ./results/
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

`scp` is fine for a handful of files. For code, prefer syncing through git
(push locally → pull on Quest) so both sides can be verified with
`git rev-parse --short HEAD` — this is more auditable than blind rsync for
project code, and it's the workflow most PI groups on Quest already expect.

## 3. Python environments

### Conda / mamba environments

- Quest provides a module-based conda/mamba stack; load it explicitly rather
  than assuming `python`/`conda` are already on `$PATH` in a non-interactive
  shell — check current module names with `module avail` (mamba/anaconda
  module names change between Quest software refreshes).
- Create/modify environments on a compute node (`salloc`), not the login node —
  package installs and solves are heavy IO/CPU operations.
- Keep environments and package caches on the project allocation, not `/home`.

### uv projects (pyproject.toml + uv.lock)

- **`pyproject.toml` and `uv.lock` are an atomic pair — always transfer both.**
  After changing dependencies: run `uv lock` locally *first*, then sync both
  files together, then run `uv sync` on the cluster. A missing `uv.lock` makes
  `uv sync` silently fail to install new packages.
- Run `uv sync` on a compute node, not the login node, and never inside a large
  concurrent job fan-out — many concurrent syncs each downloading packages can
  blow the storage quota or thrash shared filesystem IO. Sync once, before
  submitting the batch.
- **Before a first sync, check what the cluster already has — and pin to it.**
  The dominant cost of a fresh sync is PyTorch, and it is usually already on the
  cluster from earlier work; the slow part is materializing a multi-GB package
  into a new `.venv`, not only downloading it. Look before installing: the uv
  wheel cache lists cached builds by version + Python ABI + platform
  (`ls "${UV_CACHE_DIR:-$HOME/.cache/uv}"/wheels-v*/pypi/torch/`, e.g.
  `2.11.0-cp311-cp311-manylinux_2_28_x86_64`), and other projects' `.venv`s show
  what has already worked here
  (`ls <other-project>/.venv/lib/python*/site-packages | grep -i '^torch-.*dist-info'`).
  - If the project does **not** pin torch, pin it (in `pyproject.toml`, then
    `uv lock` locally, then transfer both files) to a version that is already
    cached — matching the Python minor version too, since the cache key
    includes it. Chasing the newest release forces a fresh multi-GB fetch for
    no benefit; a cached build installs in seconds. If the project already pins
    a specific torch, respect that pin.
  - "Reuse" means letting `uv sync` hit the cache. Never point a project at
    another project's `.venv`, or copy one over. Cluster-provided modules and
    existing conda envs are the equivalent check for non-uv projects.
  - For CPU-only jobs a CPU-only torch build is far smaller and installs faster
    — in `pyproject.toml`:
    ```toml
    [[tool.uv.index]]
    name = "pytorch-cpu"
    url = "https://download.pytorch.org/whl/cpu"
    explicit = true

    [tool.uv.sources]
    torch = { index = "pytorch-cpu" }
    ```
    But if a CUDA build is already cached, reusing it beats downloading a CPU
    build fresh.
- **A first-time sync is slow — run it as a job you can poll, not inline under
  a short client timeout.** Materializing a fresh env with `torch` and friends
  is a multi-GB download plus unpack that takes several minutes — longer than a
  typical command timeout (~2 min). Submit it as a small batch job
  (`sbatch --wrap "cd <remote> && <load module> && uv sync"` with the same
  partition/account flags a real job would use, an `-o uv-sync-%j.out` log,
  and ~1 hour of wall time), poll it like any other job, then verify the env
  imports work. Inline `srun` is fine for quick re-syncs after a small
  dependency change (a cache hit finishes in seconds).
- **A killed local `ssh` does not necessarily kill the remote job.** If the
  client times out or disconnects mid-sync, the remote work may keep running
  and complete. Don't assume it failed: re-check (`squeue --me`; does
  `.venv/bin/python -c "import <key_pkg>"` work?) before re-running. `uv sync`
  is idempotent, so a redundant re-run is harmless — just wasteful.
- In SLURM scripts, invoke `.venv/bin/python` directly instead of `uv run`
  where many jobs may run concurrently (avoids repeated cache-resolution
  overhead under concurrency).
- Watch for version conflicts between the CUDA-linked PyTorch stack and
  numpy/Python version choices — pin explicitly rather than letting resolvers
  pick the newest compatible set, especially when a project must run across
  more than one GPU generation.

## 4. Standard "run X on Quest" sequence

1. Preflight (SKILL.md §0).
2. Decide the remote root (project CLAUDE.md > `QUEST_ALLOCATION_ROOT`).
3. Sync the project (git push/pull, or rsync with excludes for non-code assets),
   including the full dependency chain.
4. First deploy only: set up the environment on a compute node (`uv sync` /
   conda create), then verify: `ssh "$QUEST_HOST" '<remote>/.venv/bin/python -c "import <key_pkg>"'`.
5. Write/adjust the SLURM script → continue in [slurm.md](slurm.md).
6. After jobs finish: rsync results back, report outcomes honestly
   (COMPLETED/FAILED counts from `sacct`, not just "queue is empty").
