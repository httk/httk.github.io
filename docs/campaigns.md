# Compute campaigns, small and large

For a cluster workspace reached through a mounted exchange directory and signed files, see
{doc}`workspace-daemon` for identity keys, destination setup and manager controls.

Start locally: initialize your identity and workspace, configure an executable,
create a job, run it, and collect its result. The `vasp.relax` workflow
package from [httk/workflows-vasp](https://github.com/httk/workflows-vasp)
accepts a VASP-5 POSCAR and needs no runner authoring; its runner uses the
`httk.codes.vasp` library of *httk-workflow-vasp*, which must be installed
(`pip install httk-workflow-vasp`) wherever the job runs. Other codes follow the
same pattern (`httk-workflow-<code>`; see [module directory](modules.md#simulation-code-support)). From an *httk-workflow*
checkout, with a `POSCAR` in the current directory, this uses the supplied mock
executable so no VASP installation or license is needed:

```console
$ httk setup --name "Your Name" --email you@example.org
$ httk project init --name quickstart .
$ httk workspace init --name default workspace
$ httk workspace set -w default vasp.command="$PWD/examples/mock_vasp.py"
$ httk job new 'git+https://github.com/httk/workflows-vasp#vasp-relax' --install --input structure=POSCAR
$ httk run
$ httk collect --into results.sqlite --id-base httk.quickstart
```

The mock produces synthetic numbers, not scientific results. With real VASP,
replace the mock path with your executable command. The workflow module's
[quickstart](https://docs.httk.org/httk-workflow/dev/main/quickstart.html) supplies a
POSCAR and explains each step; its `examples/quickstart.sh` is the executable
source for the complete sequence (run identity setup first).

The workflows-vasp packages finish a successful run by cleaning the OUTCAR,
replacing the POTCAR with `POTCAR.summary` and `POTCAR.sha256`, and compressing
the outputs (`OUTCAR.zst`, with an `uncompressed.sha256` manifest); readers and
collectors open the compressed files directly. `vasp.compress=none` keeps them
plain; see
[finalizing outputs](https://github.com/httk/httk-workflow-vasp/blob/main/docs/helpers.md#finalizing-outputs).

Ordinary `httk collect` streams bounded batches and reports per-job
failures without abandoning the sweep; use `--fail-fast` to stop at the first
observed failure. `collect --into` retains the complete sweep in memory to
discover its storage layout and resolve cross-job provenance. Account for that
memory cost when selecting a collection sweep.

The workspace holds durable state and provenance; collection is the boundary
where finished jobs become records in *httk-store*. Re-collecting is safe and
deduplicated. A structure input is converted to the format its destination
names, and `httk collect --into` stores its original file and an import record with the
structure; `httk job new --source-root DIR` also records the file's path
relative to `DIR` (no other path of the creating machine is ever recorded).
`httk collect --validate` opts into the record classes' own validation. Run `httk job precheck --workspace WORKSPACE` before starting managers
to report missing settings, workflows that are not installed or built, and
machine readiness.

For a remote, add and configure the SSH machine, initialize its workspace, set
that workspace's launcher and scheduler settings, then push jobs (the transfer
ships the workflows they need) and run the workspace there:

```console
httk remote add --kind ssh kappa
httk remote set kappa host=kappa.example.org username=rar \
    check_connectivity=yes
httk remote check kappa
httk workspace init kappa:/scratch/rar/httk/runs
httk launcher add --kind slurm --global cluster
httk launcher check cluster
httk workspace set -w kappa:runs manager.launch=cluster slurm.partition=batch \
    manager.workers=8 vasp.command=vasp_std
httk push kappa:runs
httk job precheck --workspace kappa:runs
httk run --workspace kappa:runs --count 1
httk pull kappa:runs
```

`push` moves every `ready` job (created and waiting to start) and
`pull` brings every `succeeded` job home; `--job`, `--state` and `--step`
replace that selection, and `httk job move --job JOB-UUID SRC DST` is the
general form. Transfers also install the workflows the jobs need at an ssh or
local destination (`--no-workflows` opts out); `httk workflow install
-w kappa:runs …` installs one without jobs. A transfer holds the jobs on
the source, copies and adopts them at the destination, and only then releases
the hold; an interrupted transfer is finished by running it again or with
`httk job move --resume`, and `httk workspace status` lists the holds. A push
leaves `away` copies at home (`httk job list --state away`) that the pull
replaces, and `httk job recover JOB` returns a lost job. A push costs one ssh connection and
one remote `httk` start, with no probe of the remote first; the
[remotes page](https://docs.httk.org/httk-workflow/dev/main/details/remotes.html) has the full cost table. Re-running a creation
script with `httk job new --tag T --duplicate-tag skip` creates only the jobs
whose tag does not exist yet in the placement, away copies included.

`SRC` and `DST` may also be workspace directories instead of registered names,
so an unregistered workspace can be addressed too. `httk job eject` moves a
job (with `--tree`, its descendants too; with `--wait`, after pausing it) out of
a workspace into a plain bundle directory, and `httk job adopt` moves such a
bundle into any workspace, without either side needing to be registered. See
the
[CLI details](https://docs.httk.org/httk-workflow/dev/main/details/workflow_cli.html).

`ssh` runs the adapter's commands through a non-interactive shell, so
`module load` lines and virtualenv activation your login shell sets up don't
apply there. Put that setup in the remote's `cli_prelude` instead of
`~/.bashrc` — it runs under `set -e` ahead of every command the adapter
sends over ssh, including the `remote check` probe but not the `tar` of a pull,
and it must not read stdin or print to stdout (job-time environments use
`environment.prelude`):

```console
httk remote set kappa cli_prelude='module load Python/3.13.5-bundle
source ~/venv/bin/activate'
```

Size tasks against the resources a manager advertises. For example, a manager
with four workers and the following capacities can pack tasks by their actual
requirements:

```console
httk run --workers 4 \
  --worker-resource procs 32 --worker-resource mem 128000 \
  --worker-resource matlab_license_slots 2
```

Requirements are `NAME = integer`. `procs` and `mem` are special: a job that
omits either is assumed to need the manager's fair share (`capacity //
--workers`), so only jobs declaring both can pack more densely than one per
worker. A job needing a resource the manager lacks, or has at 0, is never run
by that manager and appears in its idle summary. With the manager above,
`relax` runs alone while up to two `analyse` steps run concurrently because
two `matlab_license_slots` are available. Inside a SLURM allocation, the
manager derives `procs`, `gpus`, `nodes`, and `mem` from `SLURM_*` unless they
are given. Each manager owns its own allotment; `--count N` starts N managers,
splitting auto-detected capacities across them while keeping explicit
`--worker-resource` values per manager.

Package manifests can declare workflow-wide and per-step resource tables; see
the [workflow package details](https://docs.httk.org/httk-workflow/dev/main/details/workflow_packages.html)
for the manifest rules:

```toml
[workflow.resources]
procs = 4
mem = 16000            # MB

[workflow.steps.relax]
resources = { procs = 32, mem = 120000 }

[workflow.steps.analyse]
resources = { procs = 1, mem = 2000, matlab_license_slots = 1 }
```

The Python SDK can publish a dynamic requirement for the next activation:
`a.advance("analyse", resources={"procs": 1, "mem": 2000, "matlab_license_slots": 1})`.

Each workspace owns its launcher and scheduler settings. A large campaign partitions
ordinary workspaces, assigns root jobs by hash, round-robin, or explicit name,
and keeps spawned children with their parent's partition. Use
`campaign init`, `job new --campaign`, `run --campaign`, and `collect --campaign` to
manage those partitions one at a time or together. Children nest by default under
`<parent placement>/<parent job key>.children`; the workspace setting
`children.placement=flat` restores the flat layout.

Author reusable workflows as packages with an `httk_workflow.toml` manifest.
The nine-language SDK family gives the same runner surface from Python, Bash,
C, Fortran, Rust, Perl, Ada, C++, and Java. jobflow/atomate2, CWL, PWD, and
httk-v1 documents are also normal workflow language realizations.

Compiled packages declare `[workflow.build]`. Installation records
sources-only digests and builds for the installing machine; `httk workflow
build` builds and registers a binary for each other platform, so managers
execute registered artifacts and never compile jobs themselves.

## Read next

- {doc}`workflows` — finding, installing, and writing workflow packages.
- [Workflow quickstart](https://docs.httk.org/httk-workflow/dev/main/quickstart.html), [campaigns](https://docs.httk.org/httk-workflow/dev/main/campaigns.html), [collecting](https://docs.httk.org/httk-workflow/dev/main/collecting.html), and [CLI](https://docs.httk.org/httk-workflow/dev/main/workflow_cli.html).
- [Workflow package authoring](https://docs.httk.org/httk-workflow/dev/main/workflow_packages.html), [compat formats](https://docs.httk.org/httk-workflow/dev/main/workflow_compat.html), and [SDKs](https://docs.httk.org/httk-workflow/dev/main/sdks/).
- [CLI details](https://docs.httk.org/httk-workflow/dev/main/details/workflow_cli.html), [package details](https://docs.httk.org/httk-workflow/dev/main/details/workflow_packages.html), and [task-manager details](https://docs.httk.org/httk-workflow/dev/main/details/taskmanager.html).
