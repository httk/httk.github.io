# Query an OPTIMADE server

OPTIMADE is the generic HTTP interface for materials data. The client below
uses a plain `base_url`, so the same code works with any compatible provider.
Use [providers.optimade.org](https://providers.optimade.org/) to discover
provider endpoints, then assign the selected OPTIMADE base URL to `base_url`.

For the captured output below, `base_url` points at a local *httk₂*
OPTIMADE server backed by the `presentation.sqlite` store from the earlier
tutorial sequence, started in another terminal with:

```console
httk serve presentation.sqlite --no-site --port 18770
```

The client does not depend on that server implementation; replace the URL
with any provider endpoint.

## Discover and filter structures

`OptimadeStore` is the synchronous, read-only OPTIMADE client. It discovers the
service schema first, then exposes one portable search root. The element filter
is an OPTIMADE list query; it selects the Ca–Ti–O structure without relying on a
provider-specific endpoint name or database API.

```python
from httk.atomistic import UnitcellStructureView
from httk.store.optimade import OptimadeStore

base_url = "http://127.0.0.1:18770"

with OptimadeStore(base_url) as store:
    print("entry types", [entry_type.name for entry_type in store.entry_types])

    search = store.searcher()
    structure = search.variable(store.entry_type("structures"))
    search.add(
        structure.elements.has("Ca")
        & structure.elements.has("Ti")
        & structure.elements.has("O")
    )
    rows = [row for row in search.results(structure=structure)]
    print("matches", len(rows))

    for row in rows:
        remote = row.structure
        loaded = UnitcellStructureView(remote)
        print("loaded", type(remote).__name__, remote.id, loaded.elements, loaded.nsites)
```

```text
entry types ['_httk_external_database_entries', '_httk_notes', '_httk_records', 'references', '_httk_runs', 'structures', '_httk_tags', '_httk_external_database_entries~revs', ...]
matches 3
loaded OptimadeStructureRemote example-1-1 ('Ca', 'O', 'Ti') 5
loaded OptimadeStructureRemote example-1-96 ('Ca', 'O', 'Ti') 5
loaded OptimadeStructureRemote example-1-101 ('Ca', 'O', 'Ti') 5
```

Besides structures, the collected store serves its records and runs, the
standard curation families (notes, tags, external database entries,
references), and `~revs`/`~alts` endpoints for revisions and alternatives.
The three matches are the page-06 structure, the charge-free input structure
the collect step stored, and its relaxed result. Each row is an
`OptimadeStructure` (a subclass bound to this service), which retains the exact
remote OPTIMADE resource. `UnitcellStructureView` loads its structural data into the
ordinary httk atomistic interface; the conversion happens only when the view's
properties are requested. No remote write occurs. For one known entry URL,
`httk.core.fetch(url, kind="optimade")` is also available, but filtered
queries use `OptimadeStore` as shown here.
Selecting `store.entry_type("structures")` explicitly avoids ambiguity when
multiple endpoints share the same backend class.

This is the same read-only interoperability boundary as the old OMDB example,
without an OMDB-specific singleton: providers publish OPTIMADE, and httk
consumes the standard service.

## Follow relationships

When a provider exposes relationships between entries, reach them through the
searcher's `links` namespace rather than parsing the raw envelope. For a query
variable `v`, `v.links.<name>.<field>` is a depth-1 relationship filter and
`v.links.<name>` is a set-valued output: `search.results(item=v,
related=v.links.<name>)` returns each match together with a tuple of its related
records, riding along in the same response. Every returned record also exposes
`record.links.<name>` to walk one hop further, and any resource the provider did
not include is fetched by id on demand. See the
[*httk-store* OPTIMADE client guide](https://docs.httk.org/httk-store/dev/main/details/db-optimade-client.html)
for the full contract, endpoint recognition, and timeout settings.
