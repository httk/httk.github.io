# Analysis

Analysis starts with collected records, not with a new storage layer. Query a
local store using its search DSL, pass compositions and energies to
*httk-analyse*, and keep the returned hull or phase diagram as the immutable
analysis snapshot. For a binary phase diagram, the documented API is:

```python
from httk.analyse.matsci import PhaseDiagram

diagram = PhaseDiagram.from_compositions(
    [{"A": 1}, {"B": 1}, {"A": 1, "B": 1}],
    [0.0, 0.0, -2.0],
    ids=["A", "B", "AB"],
)
assert tuple(diagram.hull_indices) == (0, 1, 2)
assert diagram.energy_above_hull[2] == 0.0
```

`energy_above_hull` identifies entries above the stable lower envelope, while
`phase_lines` exposes the supported boundaries. Query stores before building a
diagram so the analysis input is explicit and reproducible. For data outside
your local store, `OptimadeStore` is the synchronous read-only OPTIMADE client;
discover an endpoint, query it, and save any resources you want to analyze
locally.

Beyond hulls, *httk-analyse* fits equations of state and analyses elastic
tensors, electronic band structures and densities of states, phonons,
molecular-dynamics series, defects and surfaces, and returns typed result
records that can be stored like any other record.

## Read next

- [Generic lower hulls](https://docs.httk.org/httk-analyse/dev/main/generic-hulls.html), [phase diagrams](https://docs.httk.org/httk-analyse/dev/main/phase-diagrams.html), [equations of state](https://docs.httk.org/httk-analyse/dev/main/equations-of-state.html), and the [full module guide](https://docs.httk.org/httk-analyse/dev/main/).
- [OPTIMADE client](https://docs.httk.org/httk-store/dev/main/details/db-optimade-client.html), [data queries](https://docs.httk.org/httk-store/dev/main/db.html), and [database details](https://docs.httk.org/httk-store/dev/main/details/db.html).
