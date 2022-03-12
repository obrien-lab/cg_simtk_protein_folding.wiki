**Table of contents**

[[_TOC_]]

#### 1. Introduction
This script runs parallel temperature replica exchange molecular dynamics (pt-REMD) simulation[^1]. This simulation is parallelized using multiple CPU processors. 

| Required Module | Required Script | Required Software |
| ------ | ------ | ------ |
| [`openmm`](http://openmm.org/)<br>[`parmed`](http://parmed.github.io/ParmEd/html/index.html)<br>[`mdtraj`](http://mdtraj.org/) | [`parse_cg_prm.py`](parse_cg_prm.py) | None |

Source code can be found [here](https://git.psu.edu/yuj179/cg_simtk_protain_folding/-/blob/master/CG_protein_parameterization/parallel_temperature_REX.py). A demo of this script can be found [here](https://git.psu.edu/yuj179/cg_simtk_protain_folding/-/tree/master/example/parallel_temperature_REX).

#### 2. Syntax
```bash
parallel_temperature_REX.py
  --ctrlfile | -f <REX.ctrl> Control file for temperature replica exchange
  [--help | -h] Print help information
```
#### 3. Parameters in Control file
| Keywords | Type | Intepretation |
| ------ | ------ | ------ |
| nwindows | int | Number of temperature windows used in pt-REMD |
| temps | list of float | Temperatures (in K) at each window |
| tpn | int | Total number of CPU processors |
| psf | string | Path to the .psf file of your CG ptotein |
| top | string | Path to the .top file of your CG ptotein |
| param | string | Path to the .prm file of your CG ptotein |
| nexch_equil | int | Number of exchange attempts in the equilibration phase |
| nsteps_equil | int | Number of sampling (simulation) steps before exchange in the equilibration phase |
| nexch_prod | int | Number of exchange attempts in the production phase |
| nsteps_prod | int| Number of sampling (simulation) steps before exchange in the production phase |
| log_file | string | Path to the log file you want to create |
| ene_file_prefix | string | Prefix of the name of the files that contain the energy of your protein |
| accp_file_prefix | string | Prefix of the name of the files that contain the acceptance ratio of each window |
| starting_strucs_t | string | Path to the .cor file of your starting structure for each window. Use index at the end of this keyword to specifiy *nwindows* starting structures. <br>E.g. starting_strucs_t1 = XXX.cor<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;starting_strucs_t2 = YYY.cor<br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;... |
| restart | 0 or 1 | Switch to restart pt-REMD at a given step *nsteps_start* when restart = 1. When you are going to restart pt-REMD, the starting structures will be automatically set as the structures at *nsteps_start* from your .dcd trajectories and the structures you specified in this control file will be omitted. |
| nsteps_start | int | Exchange step number at which restart pt-REMD. If it's less than the steps that have been done, the data after *nsteps_start* will be erased; If it's higher than the steps that have been done, it will be automatically adjusted to the correct number. |

#### 4. Examples of Control file
- To run a pt-REMD with 16 windows and 100000 exhange attempts for protein 3chy
```
nwindows = 16
temps = 280 291 304 311 320 324 326 327 328 330 334 339 344 354 364 375
tpn = 16
psf = setup/3chy_clean_ca.psf
top = setup/3chy_clean_ca.top
param = setup/3chy_clean_nscal1.1_fnn1_go_bt.prm
nexch_equil = 2
nsteps_equil = 10000
nexch_prod = 100000
nsteps_prod = 3000
log_file = info.log
ene_file_prefix = ene 
accp_file_prefix = stats
starting_strucs_t1 = setup/3chy_clean_ca.cor
starting_strucs_t2 = setup/3chy_clean_ca.cor
starting_strucs_t3 = setup/3chy_clean_ca.cor
starting_strucs_t4 = setup/3chy_clean_ca.cor
starting_strucs_t5 = setup/3chy_clean_ca.cor
starting_strucs_t6 = setup/3chy_clean_ca.cor
starting_strucs_t7 = setup/3chy_clean_ca.cor
starting_strucs_t8 = setup/3chy_clean_ca.cor
starting_strucs_t9 = setup/3chy_clean_ca.cor
starting_strucs_t10 = setup/3chy_clean_ca.cor
starting_strucs_t11 = setup/3chy_clean_ca.cor
starting_strucs_t12 = setup/3chy_clean_ca.cor
starting_strucs_t13 = setup/3chy_clean_ca.cor
starting_strucs_t14 = setup/3chy_clean_ca.cor
starting_strucs_t15 = setup/3chy_clean_ca.cor
starting_strucs_t16 = setup/3chy_clean_ca.cor
```
- To restart the previous pt-REMD at step 99000
```
nwindows = 16
temps = 280 291 304 311 320 324 326 327 328 330 334 339 344 354 364 375
tpn = 16
psf = setup/3chy_clean_ca.psf
top = setup/3chy_clean_ca.top
param = setup/3chy_clean_nscal1.1_fnn1_go_bt.prm
nexch_equil = 2
nsteps_equil = 10000
nexch_prod = 100000
nsteps_prod = 3000
log_file = info.log
ene_file_prefix = ene 
accp_file_prefix = stats
restart = 1
nsteps_start = 99000
```
#### 5. References
[^1]: Sugita, Y., & Okamoto, Y. (1999). Replica-exchange molecular dynamics method for protein folding. Chemical physics letters, 314(1-2), 141-151. https://doi.org/10.1016/S0009-2614(99)01123-9