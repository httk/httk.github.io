# *httk₂*

*httk₂* helps you load structures, run calculations, collect and serve their
results, and analyse materials. Start with {doc}`structures`, then follow
{doc}`campaigns`, {doc}`data`, and {doc}`analysis` as your task grows.

Install the complete standard toolkit with `pip install httk2`, or install just
the modules you need. The {doc}`versioned module directory <modules>` explains
which module supplies each capability and links to its snapshot-specific guide.
Python 3.12 or newer is required.

More about the {doc}`architectural design decisions <architecture>` of *httk₂*.

This site is the top-level documentation for *httk₂*. It carries an aggregate
{doc}`API reference <reference/autoapi/index>` covering the published modules (pinned to the
submodule revisions this site is built against), and each module additionally
publishes its own subsite under [docs.httk.org](https://docs.httk.org); the
{doc}`module directory <modules>` links to each one.

```{admonition} Quick links
:class: tip

- **Working with *httk₂***:
  {doc}`structures`, {doc}`data`, {doc}`campaigns`, and {doc}`analysis` — the
  ecosystem-level path from input files to results and analysis.
- **Module directory**: {doc}`modules` — every *httk₂* module and where its docs live.
- **API reference**: {doc}`reference/autoapi/index` — the aggregate reference for the published modules on this site.
- **Tutorial**: {doc}`tutorial/index` — the original short
  example sequence translated to current APIs, including the remaining gaps.
- **Walkthrough**: {doc}`walkthrough/index` — the calculation lifecycle end to end, with notes for users coming from httk v1.
- **HPC**: {doc}`hpc` — run high-throughput jobs through SLURM with *httk₂*.
- **Mounted HPC workspaces**: {doc}`workspace-daemon` — an exchange directory,
  signed file requests, operator-approved Slurm launchers and Bubblewrap-confined job attempts.
- **Example notebooks**: {doc}`notebooks/index` — runnable tours of the core and cross-module APIs.
```

The topic pages are short and practical; they link onward to the module
documentation for the complete guides and API details.

## Install

Preferably work in a Python virtual environment.

The quickest route is the [`httk2` metapackage](https://github.com/httk/httk2),
which installs the complete standard module set (`httk-core`,
`httk-atomistic`, `httk-store`, `httk-serve`, `httk-analyse`, `httk-workflow`),
each with its recommended `default` feature extras:

```bash
pip install httk2
```

Simulation-code support is separate. ABINIT, GROMACS, LAMMPS, phonopy, Quantum
ESPRESSO and VASP support are metapackage extras, and `httk2[codes]` installs
all six; CP2K and ORCA support are not yet on PyPI and install from GitHub:

```bash
pip install "httk2[qe]"
pip install "httk-workflow-cp2k @ git+https://github.com/httk/httk-workflow-cp2k"
```

The metapackage repository also serves the development workflow: its
`Makefile` can check out all module repositories (on their `develop` branches
where available, or on `main`), run `fetch`/`pull`/`push` across them, and
editable-install them into your virtual environment in one step;
`make install-<code>` and `make install-codes` also clone and install the
`httk-workflow-<code>` distributions.
See the [`httk2` README](https://github.com/httk/httk2#readme) for the details.

Alternatively, install modules individually. Install `httk-core` first — it
brings in the `httk` namespace and the shared primitives:

```bash
git clone https://github.com/httk/httk-core
cd httk-core
python -m pip install -e .
```

Then add whichever further modules you need, each the same way. For example, to add
crystal-structure support from `httk-atomistic`:

```bash
git clone https://github.com/httk/httk-atomistic
cd httk-atomistic
python -m pip install -e .
```

Each module is its own repository and can be installed independently; the shared
`httk.*` namespace lets them compose at import time.

## Module layout

The public namespace is split across independently installable distributions:
`httk-core` (`httk.core`), `httk-store` (`httk.store`),
`httk-atomistic` (`httk.atomistic`, which now also provides the file-format
I/O layer), `httk-serve` (`httk.serve`), `httk-analyse` (`httk.analyse`), and
`httk-workflow` (`httk.workflow`). Simulation-code support lives in the
`httk-workflow-<code>` distributions as `httk.codes.<code>`; see
[module directory](modules.md#simulation-code-support).

```{toctree}
:maxdepth: 2
:hidden:

modules
architecture
structures
data
serving-data
campaigns
workflows
analysis
authoring
tutorial/index
walkthrough/index
hpc
workspace-daemon
reference/autoapi/index
notebooks/index
```
