# Prepare a VASP calculation

## Projects and workspaces

A project is the durable identity and configuration scope for one research
effort. Its `httk_project/` directory is the anchor: it contains
`project.json`, the project identity, trust anchors, and project metadata.
Commands discover the nearest anchor by walking up from the current directory.
Create one anchor once for the effort; it is not a per-run directory.

A workspace is the machine-owned working area where workflow runs happen. It
contains the workspace UUID, the installed workflows (under `workflows/`), and
the job directories (under `jobs/`), which move between `jobs/<state>/` trees as
their state changes. A workspace is single-user: managers claim jobs whose
directory and `job.json` belong to the manager's account. The plain workspace name is
only a command-line lookup name in the owning machine's registry; a remote
machine resolves its own names and paths.

The two layers are related but independent. A project can record a default
workspace name, and that workspace can live outside the project directory. A
project can also be detached from a workspace, which is useful for project
metadata and signed manifests; jobs and their joins still belong to a
workspace. Moving a job between machines holds it on the source, copies its
job directory, with any seal inside, to the destination workspace, and adopts
it there.

## Initialize the project and its first workspace

The core project command creates the anchor. The workflow command then creates
and registers the first local workspace in its own `workspace/` directory inside the
project, recorded as the project default (`workspace init` refuses a non-empty
directory):

```console
httk project init --name tutorial .
httk workspace init --name default workspace
httk workspace set -w default vasp.command=vasp_std
httk workspace set -w default vasp.pseudo_library=/path/to/potpaw_PBE
```

The workspace name `default` is registered on this machine. Commands run from
this project can resolve it as the local default; a project may explicitly
record another registered name later with `httk workspace default`.

## Create and run the calculation

```console
httk job new 'git+https://github.com/httk/workflows-vasp#vasp-static' --install \
    --input structure=example.cif --parameter 'incar_tags={"ENCUT": 520}' --tag example
httk run
```

`job new` scaffolds and submits one job from the `vasp.static` workflow
package in [httk/workflows-vasp](https://github.com/httk/workflows-vasp)
(`vasp.relax` and `vasp.relax-static` work the same way). A job runs only a
workflow installed in its workspace, so `--install` installs it there first;
`httk workflow upgrade` later installs a tracked branch's new commit beside the
old one (see
[sharing a workflow by URI](https://docs.httk.org/httk-workflow/dev/main/workflow_packages.html#sharing-a-workflow-by-uri)).
The packaged VASP runners use the `httk.codes.vasp` library of
*httk-workflow-vasp*, so install that distribution
(`pip install httk-workflow-vasp`) wherever their jobs run. The
`structure` input is loaded from the CIF and written as `files/POSCAR`.
The runner's `prepare` step derives the k-point grid, assembles the POTCAR
from the pseudopotential library, and leaves `MAGMOM` and `NBANDS` to VASP's
defaults unless `incar_tags` (or, for `MAGMOM`, a `[MAGMOM=...]` in the POSCAR
comment) sets them, with any explicit `--parameter 'incar_tags={"ENCUT": 520}'`
winning over derived values. `run` executes
the manager until nothing is ready, driving the job through prepare, run, and
publish; the results and logs end up in the job directory, which moves with
the job's state, so `httk job show example` prints where it is. A finished
VASP run is finalized there: the OUTCAR is cleaned, the POTCAR is replaced by
its summary and SHA-256, and the outputs are compressed (`OUTCAR.zst`); the
`vasp.compress` setting (`none` keeps files plain) and its siblings are
described under
[finalizing outputs](https://github.com/httk/httk-workflow-vasp/blob/main/docs/helpers.md#finalizing-outputs).

The same job can be created in Python:

```python
from httk.core import load
from httk.workflow import Workspace, new_job

workspace = Workspace.default()
job = new_job(
    workspace,
    "git+https://github.com/httk/workflows-vasp#vasp-static",
    inputs={"structure": load("example.cif")},
    tag="example",
    install=True,
    provenance={"inputs": {"entity": {"type": "amdb_material", "id": "magndata:1.108"}}},
)
```

The `provenance` mapping is optional; the `entity` input edge above claims,
from creation, that this run is *for* the named database entity, by its
stable ledger key.

Both `vasp.*` settings are stored on the workspace, so they are set once, not
per job; a real `HTTK_VASP_COMMAND` environment variable remains a deployment
override and wins over the workspace setting.

See the quickstart in the versioned *httk-workflow* documentation listed by
the {doc}`module directory <../modules>`, and the
[httk/workflows-vasp](https://github.com/httk/workflows-vasp) repository for
the packaged VASP runners' inputs, parameters, and failure codes.

See also the {doc}`/campaigns` topic page for the current workflow vocabulary.
