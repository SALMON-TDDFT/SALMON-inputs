# Case index

The input and environment together define each case. `nt` is the requested duration, including the original total in the restarted direct-exchange case.

| Case | Paper | k mesh | nt | MPI | OMP/rank | Nodes | Factor mode | FFT-orbit switch |
|---|---|---:|---:|---:|---:|---:|---|---|
| `01-predictor/ace` | Figs. 1–3 | 4³ | 3876 | 8 | 1 | — | strict | unset |
| `01-predictor/learned-K2` | Figs. 1–3 | 4³ | 3876 | 8 | 1 | — | learned | unset |
| `01-predictor/learned-K4` | Figs. 1–3 | 4³ | 3876 | 8 | 1 | — | learned | unset |
| `01-predictor/learned-K8` | Figs. 1–3 | 4³ | 3876 | 8 | 1 | — | learned | unset |
| `01-predictor/learned-K12` | Figs. 1–3 | 4³ | 3876 | 8 | 1 | — | learned | unset |
| `01-predictor/learned-K16` | Figs. 1–3 | 4³ | 3876 | 8 | 1 | — | learned | unset |
| `02-timing/strict-off` | Table II | 4³ | 160 | 12 | 12 | 3 | strict | 0 |
| `02-timing/learned-off` | Table II | 4³ | 160 | 12 | 12 | 3 | learned | 0 |
| `03-scaling/nk4-nodes3` | Fig. 5(a), Appendix A; Nk4 also Table II; Nk16 also Fig. 4 | 4³ | 160 | 12 | 12 | 3 | learned | pair |
| `03-scaling/nk8-nodes20` | Fig. 5(a), Appendix A; Nk4 also Table II; Nk16 also Fig. 4 | 8³ | 160 | 80 | 12 | 20 | learned | pair |
| `03-scaling/nk16-nodes144` | Fig. 5(a), Appendix A; Nk4 also Table II; Nk16 also Fig. 4 | 16³ | 160 | 576 | 12 | 144 | learned | pair |
| `03-scaling/nk32-nodes1088` | Fig. 5(a), Appendix A; Nk4 also Table II; Nk16 also Fig. 4 | 32³ | 160 | 4352 | 12 | 1088 | learned | pair |
| `03-scaling/nk16-nodes16` | Fig. 4 | 16³ | 160 | 64 | 12 | 16 | learned | pair |
| `03-scaling/nk16-nodes36` | Fig. 4 | 16³ | 160 | 144 | 12 | 36 | learned | pair |
| `03-scaling/nk16-nodes72` | Fig. 4 | 16³ | 160 | 288 | 12 | 72 | learned | pair |
| `04-optical/nk4` | Fig. 5(b) | 4³ | 5168 | 8 | 1 | — | learned | unset |
| `04-optical/nk8` | Fig. 5(b) | 8³ | 5168 | 80 | 12 | — | learned | 1 |
| `04-optical/nk16` | Fig. 5(b) | 16³ | 5168 | 64 | 12 | — | learned | 1 |
| `04-optical/nk32` | Fig. 5(b) | 32³ | 5168 | 4352 | 12 | — | learned | 1 |
| `05-laser/nk4` | Fig. 6 | 4³ | 3876 | 12 | 12 | 3 | learned | pair |
| `05-laser/nk8` | Fig. 6 | 8³ | 3876 | 80 | 12 | 20 | learned | 1 |
| `05-laser/nk16` | Fig. 6 | 16³ | 3876 | 64 | 12 | 16 | learned | 1 |
| `05-laser/nk32` | Fig. 6 | 32³ | 3876 | 4352 | 12 | 1088 | learned | pair |
| `06-direct-validation/direct-first` | Appendix B | 4³ | 3876 | 8 | 1 | — | none | unset |
| `06-direct-validation/direct-resume` | Appendix B | 4³ | 3876 | 8 | 1 | — | none | unset |
| `06-direct-validation/ace` | Appendix B | 4³ | 3876 | 8 | 1 | — | strict | unset |
| `07-linear-extrapolation/linear-K8` | Appendix C | 4³ | 3876 | 8 | 1 | — | learned | unset |
| `00-ground-state/mac-nk4` | GS preparation for Figs. 1–3 and Appendix B/C | 4³ | 256 | 8 | 1 | — | none | unset |
| `00-ground-state/fugaku-nk4` | GS preparation for Nk4 symmetry benchmarks | 4³ | 1 | 4 | 12 | 1 | none | 1 |
