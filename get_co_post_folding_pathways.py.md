**Table of contents**

[[_TOC_]]

#### 1. Introduction
This script combines the discrete metastable states trajectories and analyzes the folding pathways.
- This script will generate a data file `pathways.dat` that contains the pathways and the corresponding percent flux. The pathways are presented as a string like "1 -> 2 -> 3", where 1, 2 and 3 are the ids of the combined set of co- and post-translational metastable states that start from 1 and are numbered following the order of original state indices. For example, if there are 10 co-translational states, the first post-translational state will has an id 11.

:warning: Must have the `msm_data.npz` files of the co- and post-translation created.

| Required Module | Required Script | Required Software |
| ------ | ------ | ------ |
| None | None | None |

Source code can be found [here](https://git.psu.edu/yuj179/cg_simtk_protain_folding/-/blob/master/Analysis_protocol/get_co_post_folding_pathways.py). A demo of this script can be found [here](https://git.psu.edu/yuj179/cg_simtk_protain_folding/-/tree/master/example/get_co_post_folding_pathways).

#### 2. Syntax
```bash
get_co_post_folding_pathways.py
  --ctrlfile | -f <pw.ctrl> Control file for pathway analysis.
  [--help | -h] Print help information.
```
#### 3. Parameters in Control file
| Keywords | Type | Intepretation |
| ------ | ------ | ------ |
| n_traj | int | Total number of trajectories for each mutant. Default is 100. |
| num_rep | int | Number of replicated post-translational trajectories for each co-translational trajectory. Default is 10. |
| mutant_type_list | list of string | Name of the mutants. Must be seperated by a white space. Default is 'fast slow'. |
| n_window | int | Number of the frames to calculate the mode value. Default is 200. |
| co_msm_data_file | string | Path to the `msm_data.npz` file of the co-translation. |
| post_msm_data_file | string | Path to the `msm_data.npz` file of the post-translation. |

#### 4. Example of Control file
```
n_traj = 50
num_rep = 10
mutant_type_list = fast slow
n_window = 200
co_msm_data_file = /storage/home/yuj179/mygroup/screening_2nd/4kjk/analysis_co_po/co-trans/msm_data.npz
post_msm_data_file = /storage/home/yuj179/mygroup/screening_2nd/4kjk/analysis/MSM/act_combine/msm_data.npz
```

#### 5. Basic theory
The folding pathways are identified as following: 

  (1) For each discrete trajectory, put the starting state at the first frame into the pathway; 

  (2) Move forward along the trajectory and find the state that is different with the last state recoded in the pathway. If the state has not yet been recorded in the pathway, then put it into the pathway. Otherwise, cut the pathway at the first place where this state is recorded and then move forward; 

  (3) Repeat step (2) until reach the end of the trajectory. 

This will yield a pathway that has no loop on the route and only records the on-pathway states for each discrete trajectory. 
