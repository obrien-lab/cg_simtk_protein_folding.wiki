#### 1. Introduction
This script collect the pre-calculated order parameters ![equation](https://latex.codecogs.com/svg.image?\inline&space;Q) and ![equation](https://latex.codecogs.com/svg.image?\inline&space;G) and output `.npy` data files for the co-translation trajectories.

| Required Module | Required Script | Required Software |
| ------ | ------ | ------ |
| None | None | None |

Source code can be found [here](https://git.psu.edu/yuj179/cg_simtk_protain_folding/-/blob/master/Analysis_protocol/get_co_trans_order_parameters.py).

#### 2. Syntax
```bash
get_co_trans_order_parameters.py
  --ctrlfile | -f <op.ctrl> Control file for collecting the order parameters.
  [--help | -h] Print help information
```
#### 3. Parameters in Control file
| Keywords | Type | Intepretation |
| ------ | ------ | ------ |
| n_traj | int | Total number of CSP trajectories for each mutant. Default is 100. |
| mutant_type_list | list of string | Name of the mutants. Must be seperated by a white space. Default is 'fast slow'. |
| prefix_dir | string | Absolute path to the directory that contains the `continuous_synthesis/` and `post_translation/` folders. |

#### 4. Example of Control file
```
n_traj = 50
mutant_type_list = fast slow
prefix_dir = /storage/home/yuj179/mygroup/screening_2nd/4kjk/
```



