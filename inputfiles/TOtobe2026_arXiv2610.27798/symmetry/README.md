# Symmetry operations for the silicon benchmarks

`sym.dat` is the unchanged symmetry-operation file used for the conventional
eight-atom diamond-Si cell in the symmetry-enabled benchmarks of
arXiv:2610.27798. The archived Fugaku timing case and the saved ground state
used for the additional Mac validation contain byte-identical copies.

The file contains 192 space-group operations. Each operation occupies three
successive lines, with four numbers per line. The first three columns give
the rotation/reflection matrix S; the fourth gives the fractional translation
t. Coordinates and translations refer to the conventional cubic cell:
r -> S r + t, modulo lattice translations.

For the z-polarized field, retaining operations with S (0,0,1)^T = (0,0,1)^T
selects 32 operations: eight rotation/reflection matrices, each with four
translations. The calculation also requires preservation of the atomic
structure, occupied projector, real-space grid, and shifted k mesh.

`sym-z-selected.dat` lists these 32 operations in their original order for
inspection. It was extracted from `sym.dat`; it is not a replacement for the
original 192-operation input file. The manuscript appendix gives generators
of this subgroup.

Copy `sym.dat` to the working directory of a symmetry-enabled calculation.
For example, from `03-scaling/nk4-nodes3/`:

```sh
cp ../../symmetry/sym.dat .
```

The original file SHA256 is
`b2b36bf134e41ee339b44564ac5ad5bbb1b36d23cc156de1db710a31cddc842a`.
