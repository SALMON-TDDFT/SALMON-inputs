# Silicon, real-time hybrid-functional acceleration, learned ACE and symmetry-based FFT reuse

## Publication information

Tomohito Otobe, **Accelerating real-time hybrid-functional calculations with learned ACE and symmetry-based FFT reuse**, arXiv:2610.27798 (2026).

- Paper: https://arxiv.org/abs/2610.27798
- DOI: https://doi.org/10.48550/arXiv.2610.27798
- Figure and table references below follow the PRB submission of 21 October 2026.

## Version of SALMON

SALMON 2.2.2 with the author's October 2026 development extensions for learned ACE, symmetry-based exchange FFT reuse (SBFR), and distributed spatial-pair FFT work. These inputs include development-only keywords and environment switches; they are not a claim of compatibility with an unmodified SALMON 2.2.2 release. `provenance.json` records the available historical executable hashes and original input hashes. The linear-extrapolation comparison used a separate predictor implementation.

This repository distributes inputs, not executable files or historical source snapshots. Use an independently validated executable supporting the recorded features. Historical binary hashes identify the original calculations; they do not approve those binaries for reuse.

## System

Diamond Si conventional cubic cell: 8 atoms, 32 valence electrons, cell side 10.26 bohr, and a 12 × 12 × 12 real-space grid. The atomic coordinates are included in every input. The supplied `pseudo/Si_rps.dat` is the author's Si norm-conserving pseudopotential (4 valence electrons; PZ-LDA reference, lmax = 2, local channel l = 2). Its hash is recorded in `provenance.json`.

## Purpose and input map

| Directory | Purpose | Paper location |
|---|---|---|
| `00-ground-state/` | Existing GS preparation inputs for the original unsymmetrized and symmetry-enabled 4³ meshes | Shared preparation |
| `01-predictor/` | Conventional ACE and learned ACE with correction intervals K = 2, 4, 8, 12, 16 | Figs. 1–3 |
| `02-timing/` | Conventional ACE/SBFR Off and learned ACE/SBFR Off at 4³ | Table II |
| `03-scaling/` | Learned ACE/SBFR On: 4³–32³ weak scaling and 16³ strong scaling | Figs. 4, 5(a), Appendix A; 4³ also supplies Table II SBFR On |
| `04-optical/` | 20-fs impulse response at 4³, 8³, 16³, 32³ | Fig. 5(b) |
| `05-laser/` | 15-fs laser response at 4³, 8³, 16³, 32³ | Fig. 6 |
| `06-direct-validation/` | Direct screened exchange (initial and restarted segments) and conventional ACE | Appendix B |
| `07-linear-extrapolation/` | Linear factor extrapolation at K = 8; compare against `01-predictor/learned-K8` | Appendix C |

## Method and conditions

HSE06 real-time TDDFT with fourth-order Taylor propagation and predictor–corrector updates. The timestep is 0.16 atomic units. GS calculations include 32 orbitals; the ACE support uses the 16 occupied orbitals. SR localization and orbital truncation are disabled. Full k-point sums are retained in exchange; symmetry reduction of independently propagated orbitals and SBFR are distinct operations.

Laser calculations use a z-polarized vector-potential cos² pulse: photon energy 1.55 eV, peak intensity 10¹² W/cm², full pulse support 10 fs, and 3876 steps (approximately 15 fs). Impulse calculations use a z kick of 10⁻⁴ atomic units and 5168 steps (approximately 20 fs). The timing/scaling cases instead contain 160 steps, with steps 1–80 and 81–160 used for learning and post-learning timings.

The original K-dependence tests retain their common **192-step warmup**; the conventional-ACE reference contains an inactive 128-step setting. The later K = 8 timing and laser sampling cases use the 80-step warmup. These historical settings have not been silently replaced by later defaults.

The final weak-scaling layouts are:

| Full k mesh | Representative k points / MPI ranks | Fugaku nodes | OpenMP threads/rank |
|---|---:|---:|---:|
| 4³ | 12 | 3 | 12 |
| 8³ | 80 | 20 | 12 |
| 16³ | 576 | 144 | 12 |
| 32³ | 4352 | 1088 | 12 |

Strong scaling at 16³ uses 16, 36, 72, and 144 nodes (64, 144, 288, and 576 MPI ranks). Optical and laser trajectories preserve their original layouts, which are not always the corresponding weak-scaling allocation. See `CASES.md` for each case.

## Preparing and running a case

Each case contains `inputfile` and a sourceable `environment.sh`. Run from the case directory so the shared relative pseudopotential path resolves correctly. For example:

```sh
cd 03-scaling/nk4-nodes3
. ./environment.sh
mpiexec -n 12 /path/to/validated/salmon < inputfile > output.log
```

Prepare a converged GS with the matching k mesh, shift convention, symmetry representation, grid, cell and pseudopotential, using a compatible code version. Place its restart contents in `gs-data/` in the selected RT case, or change `directory_read_data`. Two original GS inputs are supplied as preparation references; they do not supply GS states for every mesh. No GS/RT checkpoint data are included. `06-direct-validation/direct-resume` instead requires the RT checkpoint in `checkpoint/`.

The direct-exchange record was interrupted by its recorded wall-time limit and resumed: the plotted trajectory uses 676 initial steps plus 3200 resumed steps. The archived `nt` remains the requested total of 3876. For a new uninterrupted calculation, adapt checkpoint locations and shutdown controls to the target machine.

### Symmetry-operation file

The original `symmetry/sym.dat` and the 32 operations preserving the
z-polarized field are provided in [symmetry/](symmetry/). Copy the original
file into each symmetry-enabled case directory before running. The
[symmetry notes](symmetry/README.md) describe the file format and selection rule.

### Execution switches matter

- `SALMON_FACTOR_HISTORY=strict`: conventional ACE without learned temporal prediction.
- `SALMON_FACTOR_HISTORY=learned`: learned ACE; the correction interval is set in the namelist.
- `SALMON_EXX_FFT_ORBITS=0`: full-row mesh FFT reference, with the orbital symmetry reduction still enabled where specified.
- `SALMON_EXX_FFT_ORBITS=1`: the original symmetry-row FFT reuse implementation.
- `SALMON_EXX_FFT_ORBITS=pair`: symmetry-row FFT reuse with distributed spatial-pair work used for the final scaling series.

The value `pair` concerns the distribution of density-matrix spatial pairs; it is not the separate conjugate orbital-pair optimization. Cases predating SBFR leave this switch unset. Clear unrelated inherited `SALMON_*` overrides before reproducing a case. The linear-extrapolation case requires its recorded linear-predictor implementation; changing only `environment.sh` does not turn the learned predictor into linear extrapolation.

## Provenance and checks

Only `directory_read_data` and `file_pseudo(1)` paths were changed for portability; all other namelist values were retained. Original SHA-256 hashes and relative archive source identifiers are in `provenance.json`. The publication-facing paths omit personal home and project filesystem locations. `SHA256SUMS` covers the distributed files. Verify with:

```sh
shasum -a 256 -c SHA256SUMS
```

No new simulations were run while preparing this input collection. Numerical outputs are available from the author upon reasonable request, as stated in the paper.
