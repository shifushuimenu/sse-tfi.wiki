# Recommended test cases for code verification
## 1. Paramagnetic spins
Input file: 
~~~~
J_1 		= 0.0 ! (+1.0) Set to zero !
hx  		= 1.0
beta 		= 20.0 ! Changed inside the source code file by hand.
nx   		= 3
ny   		= 3
n_sites 	= 9
ntherm_step = 10000
nmeas_step  = 10000
Nbin        = 10
~~~~

* In `ssetfi_main.f90`, set `J_interaction_matrix(:,:) = 0` so that long-range interactions 
are set to zero and \
in the input file `simparams.in` set `J_1=0` to remove also the 
nearest neighbour interactions. 
* By comparing the energy curve E(T) with exact diagonalization one can check that the energy scales are correct.
* High-precision run for one data point (hx, T).

## 2. Ferromagnetic nearest neighbour interactions 
* Set the interactions to a very small ferromagnetic (FM) value: `J_interaction_matrix(:,:) = -0.01` (Note the minus sign for FM interactions) \
The energy curve E(T) should be almost identical to the paramagnetic case if the constants added to the Hamiltonian 
have been properly subtracted. 

## 3. Plaquette- and bond-based update combined together

![Caption here](https://github.com/shifushuimenu/SSE_TFI/blob/master/figures/compare_AFM_ferri_hx0.8-1.png)
![Caption here](https://github.com/shifushuimenu/SSE_TFI/blob/master/figures/compare_AFM_ferri_temp0.3-1.png)

## 4. Site-dependent longitudinal field 
<img src="https://github.com/shifushuimenu/SSE_TFI/blob/longitudinal_field/figures/verify_nnAFM_hzinhomog.png" width="400">
 
## 5. Rydberg chain: AFM interactions, 1/r^6 decay, longitudinal field
<img src="https://github.com/shifushuimenu/SSE_TFI/blob/longitudinal_field/figures/Szq_Rydberg_chain_L10.png" width="400">