#### 1. Introduction
This script estimates the [Jensen-Shannon divergence (JSD)](https://en.wikipedia.org/wiki/Jensen%E2%80%93Shannon_divergence) for the post-translational mirocstates or metastable states in the function of time.
- If user specifies to calculate JSD for mirocstates, this script will generate a data file `JS_div_micro.dat` that contains the columns `Time(s)`: folding time; `P1`, `P2`, ... : JSD of each metastable states and `JSD`: JSD for microstates.
- If user specifies to calculate JSD for metastable states, this script will generate a data file `JS_div_meta.dat` that contains the columns `Time(s)`: folding time and `JSD`: JSD for metastable states.

| Required Module | Required Script | Required Software |
| ------ | ------ | ------ |
| `scipy` | None | None |

Source code can be found [here](https://git.psu.edu/yuj179/cg_simtk_protain_folding/-/blob/master/Analysis_protocol/post_trans_JS_divergence.py). A demo of this script can be found [here](https://git.psu.edu/yuj179/cg_simtk_protain_folding/-/tree/master/example/post_trans_JS_divergence).

#### 2. Syntax
```bash
post_trans_JS_divergence.py
  --ctrlfile | -f <jsd.ctrl> Control file for JSD estimation.
  [--help | -h] Print help information
```
#### 3. Parameters in Control file
| Keywords | Type | Intepretation |
| ------ | ------ | ------ |
| dt | float | Time step (in nanoseconds) of the CG simulation. Default is 0.000015 ns. |
| nsave | int | Number of steps of saving one frame in the trajectory. Default is 5000. |
| alpha | float | The scaling factor (![equation](https://latex.codecogs.com/svg.image?\inline&space;\alpha)) used to convert the experimental time scale (*in vivo*, ![equation](https://latex.codecogs.com/svg.image?\inline&space;\tau^{\text{exp}}) in s) to simulation time scale (![equation](https://latex.codecogs.com/svg.image?\inline&space;\tau^{\text{sim}}) in ns) by ![equation](https://latex.codecogs.com/svg.image?\inline&space;\tau^{\text{sim}}&space;=&space;\frac{1}{\alpha}\tau^{\text{exp}}&space;\times&space;10^9). Default is 4331293.0. |
| n_window | int | Number of the frames to calculate the mode value. Default is 200. |
| n_traj | int | Total number of co-translational trajectories for each mutant. Default is 100. |
| num_rep | int | Number of post-translational replicates of each co-translational trajectory. Default is 10. |
| mutant_type_list | list of string | Name of the mutants. Must be seperated by a white space. Default is 'fast slow'. |
| msm_data_file | string | Path to the `msm_data.npz` file of post-translation. Default is "./msm_data.npz". |
| state_type | string | "micro" or "meta". Default is "micro". |

#### 4. Example of Control file
```
dt = 0.000015
nsave = 5000
alpha = 4331293.0
n_window = 200
n_traj = 50
num_rep = 10
mutant_type_list = fast slow
msm_data_file = /storage/home/yuj179/mygroup/screening_2nd/4kjk/analysis/MSM/act_combine/msm_data.npz
state_type = meta
```



