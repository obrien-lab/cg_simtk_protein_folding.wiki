#### 1. Introduction
This script runs temperature quenching simulation where the system is first heated to a very high temperature (usually 800 K) quickly to make protein totally unfolded and then cooled down to the physiological temperature to moniter the refolding of the protein. This simulation is parallelized using CPU processors and can also be run on GPUs. Simulations can be automatically terminated when the protein reaches the native state (Q threshold). 

| Required Module | Required Script | Required Software |
| ------ | ------ | ------ |
| [`openmm`](http://openmm.org/)<br>[`parmed`](http://parmed.github.io/ParmEd/html/index.html) | [`parse_cg_prm.py`](parse_cg_prm.py) | None |

Source code can be found [here](../blob/master/CG_protein_parameterization/temperature_quenching.py). A demo of this script can be found [here](../tree/master/example/temperature_quenching).

#### 2. Syntax
```bash
temperature_quenching.py
  --ctrlfile | -f <TQ.ctrl> Control file for temperature quenching
  [--help | -h] Print help information
```
#### 3. Parameters in Control file
| Keywords | Type | Intepretation |
| ------ | ------ | ------ |
| use_gpu | 0 or 1 | Use CUDA platform to run simulations if equals 1; Use CPU platform to run simulations if equals 0 |
| tpn | int | Total number of CPU processors. <br>:warning: When you use GPU, `tpn = 1` will run trajectories one by one. Set *tpn* > 1 will run *tpn*/*ppn* trajectories simultaneously on *tpn*/*ppn* GPUs. Make sure the number of GPUs you request is identical to *tpn*/*ppn*. |
| ppn | int | Number of CPU processors used for each trajectory. <br>:warning: When you use GPUs, `ppn = 1` is recommonded. |
| num_traj | int | Total number of trajectories used in this simulation. Note that *num_traj* can be larger than *tpn* / *ppn*, in which case the trajectories that don't have CPU processors allocated will wait in a queue. |
| psf | string | Path to the .psf file of your CG ptotein |
| top | string | Path to the .top file of your CG ptotein |
| param | string | Path to the .prm file of your CG ptotein |
| starting_strucs | string | Path to the .cor file of your starting structure |
| nsteps_equil | int | Number of simulation steps run in the equilibration phase. Default 4000000, i.e., 60 ns.|
| temp_equil | float | Temperature (in K) set in the equilibration phase. Use a high temperature like 800 K to force the protein totally unfolded. |
| nsteps_prod | int | Number of simulation steps run in the production phase. Default 6667000, i.e., 100 ns. |
| temp_prod | float | Temperature (in K) set in the production phase. Use a physiological temperature like 310 K to monitor the protein refolding. |
| nsteps_save | int | Number of simulation steps to save a frame in the trajectory. Default 1000. |
| Q_threshold | float | Threshold of the fraction of native contacts (Q) to identify the native state. If the total simulation steps `nsteps_prod` is not reached, simulation will be terminated when Q persistently higher than *Q_threshold* for 750 ps. |
| secondary_structure_def | string | Path to a file contains the secondary structure definition. <br>The format of this file is: "idx start_resid end_resid". |
| log_file | string | Path to the log file you want to create |
| restart | 0 or 1 | Switch to restart temperature quenching simulations when it equals 1. The script will automatically detect which trajectory is uncompleted and will rerun the simulation for those uncompleted trajectories. |

#### 4. Examples of input files
- To run temperature quenching simulations with 500 trajectories, 4 CPU processors and 1 processor for each trajectory, the control file is
```
tpn = 4
ppn = 1
num_traj = 500
psf = setup/1shf_clean_ca.psf
top = setup/1shf_clean_ca.top
param = setup/1shf_clean_nscal1.4962_fnn1_go_bt.prm
starting_strucs = setup/1shf_clean_ca.cor
temp_equil = 1000
temp_prod = 310
Q_threshold = 0.75
secondary_structure_def = setup/secondary_struc_defs.txt
log_file = info.log
restart = 1
```
- The contents of secondary_struc_defs.txt
```
1 3 6
2 24 30
3 36 41
4 47 51
```



