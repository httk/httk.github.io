# Collect the results

The standard VASP collector reads each job's final `CONTCAR` and `OUTCAR`,
which the relaxation leaves in the job's persistent `run/` directory (compressed
there by default, as `OUTCAR.zst`; the collector reads either form).
Collecting into SQLite stores the relaxed structures, the typed total-energy
records (`TotalEnergyRecord`), and the provenance `Run`s. Each energy record carries a
`product_of` edge naming the relaxed structure it describes, and each run
carries its input and output edges:

```console
httk collect --into presentation.sqlite --id-base example --upgrade
```

Page 06 created this store with only the unit-cell structure family, so the
first collect into it needs `--upgrade` to add the record, run and file
families; the change is additive, but keep a backup of a store you care about
first. A fresh `--into` file needs no flag. Records are stored as they are;
`--validate` opts in to their record classes' own checks (see the
[collecting guide](https://docs.httk.org/httk-workflow/dev/main/collecting.html)).

The custom extractor detour is intentionally omitted here. The standard
collector already publishes the records needed for the phase diagram; custom
file formats belong in the dedicated workflow and store guides.

Here is a short store query showing what landed. Relationships are searched
through the `links` namespace: `record.links.product_of == structure` joins
every energy record to the structure it is a product of. Edges name a
structure by its store id, which all its revisions share, so `only_latest=True`
keeps one row per current pair when a later sweep revises a structure:

```python
from httk.atomistic import UnitcellStructureView
from httk.atomistic.storage.records import UnitcellStructureRecord
from httk.core import Run, TotalEnergyRecord
from httk.store import SqliteStore

store = SqliteStore("presentation.sqlite")

search = store.searcher(only_latest=True)
structure = search.variable(UnitcellStructureRecord)
record = search.variable(TotalEnergyRecord)
search.add(record.links.product_of == structure)
pairs = list(search.results(structure=structure, record=record))
for row in pairs:
    print(UnitcellStructureView(row.structure).chemical_formula_reduced, row.record.total_energy)

search = store.searcher(only_latest=True)
run = search.variable(Run)
print("structures with energies", len(pairs), "runs", len(search.results(run=run)))
```

Page 12 feeds those same pairs to `PhaseDiagram.from_structures`.
