Output for the background will be under the location name in the output subdirectory. Output of the PMFs and NOBS files will be in the PMFdata subdirectory. The format for the PMF and NOBS are as follows:

PMF Output
```
# ############################################################
#     # MADHAT (Model-Agnostic Dark Halo Analysis Tool) Fermi PMF
#     # Ref: Atwood et al. [Fermi-LAT] [arXiv:0902.1089]; P. Bruel et al. [Fermi-LAT] [arXiv:1810.11394]; S. Abdollahi et al. [Fermi-LAT] [arXiv:2201.11184]; J. Ballet et al. [Fermi-LAT] [arXiv:2307.12546]
#     #
#     # Column 1: number of photons, N
#     # Columns 2-J: PMF value for N photons for a given dwarf and energy bin (ascending ID# [1-J] with energy bin oscillating, with 8bpd energy bins)
#     ###########################################################
0	0       ... (J-1 additional columns)
1	0
2	0
3	0
4	0
5	0
6	0
7	0
8	0
9	0
10	0
...
```


NOBS Output
```
# ############################################################
# # MADHAT (Model-Agnostic Dark Halo Analysis Tool) Fermi NOBS
# # Ref: Atwood et al. [Fermi-LAT] [arXiv:0902.1089]; P. Bruel et al. [Fermi-LAT] [arXiv:1810.11394]
# #
# # Column 1: ID# of the dwarf galaxy
# # Column 2: current energy bin# (increases with energy of bin, with 8bpd energy bins)
# # Column 3: number of observed photons, N_O_ij
# # Column 4: exposure = average effective area (A_eff) multiplied by observation time (T_obs)
# ###########################################################
1	1	N_O_ij	A_eff
1	2	N_O_ij	A_eff
1	3	N_O_ij	A_eff
1	4	N_O_ij	A_eff
1	5	N_O_ij	A_eff
1	6	N_O_ij	A_eff
1	7	N_O_ij	A_eff
1	8	N_O_ij	A_eff
1	9	N_O_ij	A_eff
1	10	N_O_ij	A_eff
1	11	N_O_ij	A_eff
1	12	N_O_ij	A_eff
1	13	N_O_ij	A_eff
1	14	N_O_ij	A_eff
1	15	N_O_ij	A_eff
1	16	N_O_ij	A_eff
...
```

