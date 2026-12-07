# Structures and file formats

Load a structure with `httk.core.load("file.cif")`, then use
`UnitcellStructureView` when you need the full unit cell. The
registered *httk-atomistic* readers cover CIF/mCIF, POSCAR/CONTCAR, the VASP
outputs (OUTCAR, OSZICAR, XDATCAR, WAVECAR), Quantum ESPRESSO, ABINIT and CP2K
structure files, LAMMPS dumps and data files, and trajectory JSONL; pass
`raw=True` to `load` when you need the neutral format-level payload instead of
an atomistic structure.

Views are immutable, multi-format access to one backend, so a structure can be
read as a unit cell or as a plain `(lattice, positions, numbers)` triple. The
unit-cell backend stays exact by default; `PlainStructureView` eagerly converts
to a lossy float triple for interoperability, while other numeric views are
chosen explicitly when that presentation is wanted.

```python
from pathlib import Path
from tempfile import TemporaryDirectory

from httk.core import load, save
from httk.atomistic import PlainStructureView, UnitcellStructureView

cif = """data_nacl
_cell_length_a 5.64
_cell_length_b 5.64
_cell_length_c 5.64
_cell_angle_alpha 90
_cell_angle_beta 90
_cell_angle_gamma 90
loop_
_space_group_symop_operation_xyz
'x, y, z'
loop_
_atom_site_label
_atom_site_type_symbol
_atom_site_fract_x
_atom_site_fract_y
_atom_site_fract_z
Na1 Na 0 0 0
Cl1 Cl 0.5 0.5 0.5
"""

with TemporaryDirectory() as directory:
    path = Path(directory) / "NaCl.cif"
    path.write_text(cif)
    original = load(path)
    unitcell = UnitcellStructureView(original)
    lattice, positions, numbers = PlainStructureView(unitcell)
    save(original, Path(directory) / "copy.cif")
```

Keep `original` as the source of truth: a numeric presentation does not replace
its exact data. Filename saves replace their destination only after writing
successfully, including when a lazy object is saved over its source filename.

An asymmetric unit records a space group and one representative per symmetry
orbit; expand it to a full unit cell only when the calculation needs it.
Precision is a recorded claim from the source digits or stated uncertainties,
not a universal tolerance. Use exact integer supercell transformations when a
larger cell is needed. `band_path` returns an exact HPKOT band-structure path
together with the primitive cell its k-points refer to; running it again on
that cell returns the same cell. Bridges expose the same data to ASE and
pymatgen without making either library the structure model.

A structure can also carry a covalent bond network, read from a CIF bond loop,
supplied by the caller, or found from covalent radii. Classification then has two
more levels between the Wyckoff-only prototype and the refined one: an anonymous
protonettype and an assigned protonetstructure, whose labels add the bonding net,
the bond shape at each site and, on molecular bonds, a torsion letter.
`structure.bonds_dimensions` tells whether the bonded atoms form molecules,
chains, layers or frameworks, and stored structures can be searched on it as
`_httk_bonds.dimensions`. Torsions stated by a CIF `_geom_torsion_` loop are
kept with the network. `cif_references` returns the bibliography of a CIF block
as reference records.

## Read next

- [Core views](https://docs.httk.org/httk-core/dev/main/view_backend_pattern.html) and [view details](https://docs.httk.org/httk-core/dev/main/details/view_backend_pattern.html); [datastreams](https://docs.httk.org/httk-core/dev/main/datastreams.html) and [details](https://docs.httk.org/httk-core/dev/main/details/datastreams.html).
- [Atomistic structures](https://docs.httk.org/httk-atomistic/dev/main/structures.html), [asymmetric units](https://docs.httk.org/httk-atomistic/dev/main/asu.html), [precision](https://docs.httk.org/httk-atomistic/dev/main/precision.html), [periodicity](https://docs.httk.org/httk-atomistic/dev/main/periodicity.html), [band-structure paths](https://docs.httk.org/httk-atomistic/dev/main/band-paths.html), and [material-information levels](https://docs.httk.org/httk-atomistic/dev/main/prototypes.html), including [bonding-net labels](https://docs.httk.org/httk-atomistic/dev/main/prototypes.html#bonding-net-labels).
- [Structure details](https://docs.httk.org/httk-atomistic/dev/main/details/structures.html), [ASU details](https://docs.httk.org/httk-atomistic/dev/main/details/asu.html), [precision details](https://docs.httk.org/httk-atomistic/dev/main/details/precision.html), and [periodicity details](https://docs.httk.org/httk-atomistic/dev/main/details/periodicity.html).
- [CIF](https://docs.httk.org/httk-atomistic/dev/main/cif.html), [POSCAR](https://docs.httk.org/httk-atomistic/dev/main/poscar.html), [VASP outputs](https://docs.httk.org/httk-atomistic/dev/main/vasp_outputs.html), and [WAVECAR](https://docs.httk.org/httk-atomistic/dev/main/wavecar.html) readers.
