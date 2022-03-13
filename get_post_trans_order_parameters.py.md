#### 1. Introduction
This script collect the pre-calculated order parameters ![equation](https://latex.codecogs.com/svg.image?\inline&space;Q_{\mathrm{act}}) and ![equation](https://latex.codecogs.com/svg.image?\inline&space;G) and output `.npy` data files for the post-translation trajectories.

| Required Module | Required Script | Required Software |
| ------ | ------ | ------ |
| [`mdtraj`](http://mdtraj.org/)<br>[`parmed`](http://parmed.github.io/ParmEd/html/index.html) | [`calc_native_contact_fraction.pl`](./calc_native_contact_fraction.pl)<br>[`calc_entanglement_number.pl`](./calc_entanglement_number.pl) | None |

Source code can be found [here](https://git.psu.edu/yuj179/cg_simtk_protain_folding/-/blob/master/Analysis_protocol/get_post_trans_order_parameters.py). 

#### 2. Syntax
```bash
get_post_trans_order_parameters.py
  --ctrlfile | -f <op.ctrl> Control file for collecting the order parameters.
  [--help | -h] Print help information
```
#### 3. Parameters in Control file
| Keywords | Type | Intepretation |
| ------ | ------ | ------ |
| n_traj | int | Total number of CSP trajectories for each mutant. Default is 100. |
| rep_per_traj | int | Number of replicates of post-translation trajectories for each CSP trajectory. Default is 10. |
| mutant_type_list | list of string | Name of the mutants. Must be seperated by a white space. Default is 'fast slow'. |
| act_mask | string | Amber-style mask string for selecting the active pocket residues. |
| prefix_dir | string | Absolute path to the directory that contains the `continuous_synthesis/` and `post_translation/` folders. |

#### 4. Example of Control file
```
n_traj = 50
rep_per_traj = 10
mutant_type_list = fast slow
act_mask = 4, 5, 6, 7, 8, 9, 12, 13, 14, 15, 16, 17, 18, 19, 20, 21, 22, 23, 24, 25, 26, 27, 28, 29, 30, 31, 32, 33, 34, 35, 36, 40, 41, 42, 43, 44, 45, 46, 47, 48, 49, 50, 51, 52, 53, 54, 55, 56, 57, 61, 62, 63, 64, 65, 66, 67, 74, 75, 76, 77, 78, 79, 80, 81, 92, 93, 94, 95, 96, 97, 98, 99, 100, 101, 102, 103, 111, 112, 113, 114, 115, 119, 121, 122, 123, 124, 125, 126, 151, 152, 153, 154
prefix_dir = /gpfs/group/epo2/default/yuj179/screening_2nd/4kjk/
```



