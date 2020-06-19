# Recommended test cases for code verification
## 1. Paramagnetic spins
* In `ssetfi_main.f90`, set `J_interaction_matrix(:,:) = 0` so that long-range interactions 
are set to zero and \
in the input file `simparams.in` set `J_1=0` to remove also the 
nearest neighbour interactions. 
* By comparing the energy curve E(T) with exact diagonalization one can check that the energy scales are correct.
* High-precision run for one data point (h_x, T).

## 2. Ferromagnetic nearest neighbour interactions 
