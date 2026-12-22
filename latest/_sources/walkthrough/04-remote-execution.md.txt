# Running on a remote HPC system

Once a bulk set of runs exists (page {doc}`03-bulk-runs`), the next step is to
push them to a cluster and start managers there. In *httk₂* a cluster is a
*remote*: a machine definition made from a packaged adapter template, plus a
workspace that the remote owns. *httk₂* never installs software on the cluster
for you — you log in and set *httk₂* up yourself, then *httk₂* only verifies that
it answers.

Install *httk₂* on the far side first (log in and, e.g., `pipx install
httk-workflow`), then define and check the SSH remote. A remote only describes
how to reach a machine; it is not the manager launcher:

```console
httk remote add kappa --kind ssh host=kappa.example.org username=rar
httk remote check kappa
```

`remote add` applies its `KEY=VALUE` settings as `remote set` does, so later
changes use `httk remote set kappa KEY=VALUE`. With
`httk remote set kappa connection_reuse=yes` (or `httk config set
connection_reuse=yes` for every remote), later calls reuse one ssh connection
for ten minutes instead of logging in again (a cluster that asks for a
password or second factor also needs `interactive_auth=yes`). See the
[remotes page](https://docs.httk.org/httk-workflow/dev/main/details/remotes.html#connection-reuse).

`remote check` verifies that `httk` answers over the adapter's
*non-interactive* shell and reports its version. This matters: a `module load`
guarded by an interactivity test in `.bashrc` works when you log in but not in
the shell the adapter uses. If `httk` is not on the default path there, point
at a specific binary with `remote set kappa
httk_command="/proj/venv/bin/httk"` instead.

More often the whole environment is missing, not just the binary: `ssh` runs
the adapter's commands through a non-interactive shell, so `module load`
lines and virtualenv activation that your login shell sets up never run
there. Put that setup in the remote's `cli_prelude` instead of `~/.bashrc` — it
runs under `set -e` ahead of every `httk` command the adapter sends over ssh, including the
`remote check` probe above but not the `tar` of a pull; it must not read stdin
or print to stdout — and note it is distinct from the
`environment.prelude` workspace setting below: the adapter `cli_prelude`
runs before each `httk` command the CLI sends over ssh, while `environment.prelude` is
applied later by the manager once it is already running on kappa.

```console
httk remote set kappa cli_prelude='module load Python/3.13.5-bundle
source ~/venv/bin/activate'
```

```{admonition} In httk v1
:class: note

`httk-computer-setup` copied a scheduler-specific computer template into
`ht.project/computers/kappa/` and ran an interactive `make_config`, then
`httk-computer-install kappa` ran the template's `install` script *on the
cluster*. *httk₂* never installs software remotely: `remote check` only
verifies. An old computer bundle can be mapped with `httk remote
import-v1`, which reads its assignment-only `config` — the legacy shell code
(`push`, `pull`, `install`, `command`) is never executed.
```

## Give the workspace a manager launcher

The machine that owns a workspace chooses its path. Initialize the workspace on
the remote, install/check the Slurm launcher there, then set the launcher and
scheduler settings on the workspace itself:

```console
httk workspace init kappa:/scratch/rar/httk/runs
httk launcher add --kind slurm --global cluster
httk launcher check cluster
httk workspace set -w kappa:runs manager.launch=cluster manager.count=1 \
    slurm.partition=batch slurm.time_limit=01:00:00 \
    manager.workers=8 \
    'environment.prelude=module load httk vasp' \
    manager.command=httk vasp.command=vasp_std
```

One `workspace set` call is one validated write and, for a remote workspace,
one ssh command; `httk workspace unset -w WS KEY...` removes settings.

The launcher and scheduler settings live with the workspace, not with the
remote:
`slurm.account`, `slurm.partition`, `slurm.time_limit`, `slurm.nodes`,
`slurm.ntasks`, `slurm.ntasks_per_node`, `slurm.cpus_per_task`, `slurm.mem`,
`slurm.gres`, and `slurm.reservation` become batch directives,
`slurm.time_limit_max` bounds a per-start `httk run --time-limit`
(by default it may only shorten `slurm.time_limit`), and `manager.workers`
supplies the default worker count. A GPU request (`slurm.gres=gpu:N`, or
`--gpus`, `--gpus-per-node`, `--gpus-per-task` in `slurm.sbatch_options`) is
detected in the allocation, and the VASP launch wrapper then plans a GPU run
(`NCORE = 1`; VASP's GPU port wants one rank per GPU). Other `sbatch` long options go in
`slurm.sbatch_options`, e.g. `httk launcher set cluster
'slurm.sbatch_options=--qos=high --constraint=rome'`.

```{admonition} In httk v1
:class: note

Per-queue `config.<queue>` files carried the scheduler knobs, and a queue was
a first-class concept you selected. In *httk₂* there are no queues: the same
knobs are per-workspace settings under the `slurm.*` and `manager.*` names,
and the remote workspace owns them.
```

## Transfer, run, and check

`push [SRC] DST` sends every `ready` job up, `pull SRC [DST]` brings
every `succeeded` job home, and `job move SRC DST` is the general form.
A job runs only a workflow installed in its workspace; the transfer installs
the workflows the jobs need on kappa (`--no-workflows` opts out). A push costs one ssh connection and one remote
`httk` start, with no probe of the remote first; the
[remotes page](https://docs.httk.org/httk-workflow/dev/main/details/remotes.html) has the full cost table. Then run the
workspace. The same commands work on the login node, through a
self-addressed `machine_names` name, or from the desk via the remote:

```console
httk push kappa:runs
httk job precheck --workspace kappa:runs
httk run --workspace kappa:runs --count 1
httk workspace status kappa:runs
```

A push keeps an inert *away copy* of each job at home (`--no-keep` opts out);
`httk job list --state away` shows what you are still waiting for. If a job is
lost on kappa, `httk job recover JOB` returns it to `ready` to push again.

`precheck` reports readiness — declared-environment resolution, whether the
workflow and its calls are installed and built, whether a live manager can
claim the jobs, and any required staged inputs — before you start managers. `run --workspace
kappa:runs` reaches the machine through the remote adapter when necessary,
then runs the workspace's configured launcher there. The workspace settings,
including `manager.launch`, determine how managers start; the remote itself
only transfers jobs and runs commands on the machine.

The v1 mindset of one task per manager maps to a worker pool with explicit
resource capacities: use `--workers` for concurrency and repeat
`--worker-resource` for the resources each manager can allot. For example:

```console
httk run --workers 4 \
  --worker-resource procs 32 --worker-resource mem 128000 \
  --worker-resource matlab_license_slots 2
```

Each manager owns its own allotment, so `--count N` starts N managers with
auto-detected capacities split between them while explicit resource values
remain per manager. A job requiring a resource a manager lacks is left idle
and shown in that manager's summary.

Allocations end. A step that can stop early declares `warntime` and gets a
stop warning that long before its deadline; the VASP relaxations declare five
minutes and stop VASP cleanly then, so a later manager resumes them. Which
failures are retried automatically, such as a manager lost with its
allocation, is the workflow's `[workflow.retry_policy]`; see
[winding down before the deadline](https://docs.httk.org/httk-workflow/dev/main/details/taskmanager.html#winding-down-before-the-deadline)
and [retry policies](https://docs.httk.org/httk-workflow/dev/main/details/workflow_packages.html#workflow-retry-policy).

```{admonition} In httk v1
:class: note

`httk-tasks-send-to-computer kappa Runs/` renamed the `ht.task.*` directories
to assign them and rsync'd them across; `httk-tasks-start-taskmanager kappa`
submitted `taskmanager.sh` with `sbatch`; `httk-tasks-status` counted
directories in `ht.waitstart/`, `ht.running/`, and `ht.finished/`. Those three
are replaced by `job move`, `run`, and `workspace status`.
```

## Read next

- {doc}`../tutorial/10-run-remotely` — the same flow, end to end.
- {doc}`05-fetching-results` — bringing finished jobs home.
- {doc}`../campaigns` — scaling this to a partitioned campaign.
- [Task manager](https://docs.httk.org/httk-workflow/dev/main/running.html) and
  [task-manager details](https://docs.httk.org/httk-workflow/dev/main/details/taskmanager.html).
- [CLI details](https://docs.httk.org/httk-workflow/dev/main/details/workflow_cli.html) and
  [launcher authoring](https://docs.httk.org/httk-workflow/dev/main/details/launcher_authoring.html).
