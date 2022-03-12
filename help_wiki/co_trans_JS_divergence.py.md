**Table of contents**

[[_TOC_]]

#### 1. Introduction
This script estimates the [Jensen-Shannon divergence (JSD)](https://en.wikipedia.org/wiki/Jensen%E2%80%93Shannon_divergence) for the co-translational mirocstates or metastable states in the function of nascent chain length.
- If user specifies to calculate JSD for mirocstates, this script will generate a data file `JS_div_micro.dat` that contains the columns `NC_len`: nascent chain length; `C1`, `C2`, ... : JSD of each metastable states and `JSD`: JSD for microstates.
- If user specifies to calculate JSD for metastable states, this script will generate a data file `JS_div_meta.dat` that contains the columns `NC_len`: nascent chain length and `JSD`: JSD for metastable states.

:warning: Must have the `.npy` files of the order parameters created by [`get_co_trans_order_parameters.py`](./get_co_trans_order_parameters.py) before use.

| Required Module | Required Script | Required Software |
| ------ | ------ | ------ |
| `scipy` | None | None |

Source code can be found [here](https://git.psu.edu/yuj179/cg_simtk_protain_folding/-/blob/master/Analysis_protocol/co_trans_JS_divergence.py). A demo of this script can be found [here](https://git.psu.edu/yuj179/cg_simtk_protain_folding/-/tree/master/example/co_trans_JS_divergence).

#### 2. Syntax
```bash
co_trans_JS_divergence.py
  --ctrlfile | -f <jsd.ctrl> Control file for JSD estimation.
  [--help | -h] Print help information
```
#### 3. Parameters in Control file
| Keywords | Type | Intepretation |
| ------ | ------ | ------ |
| n_traj | int | Total number of trajectories for each mutant. Default is 100. |
| mutant_type_list | list of string | Name of the mutants. Must be seperated by a white space. Default is 'fast slow'. |
| co_msm_data_file | string | Path to the `msm_data.npz` file of co-translation. Default is "./msm_data.npz". |
| co_TS_data_dir | string | Path to the `.npy` files of the order parameters of co-translation. Default is "./". |
| num_sample | int | Number of last frames that user wants to use for each nascent chain length. Default is 1. |
| state_type | string | "micro" or "meta". Default is "micro". |

#### 4. Example of Control file
```
n_traj = 50
mutant_type_list = fast slow
co_msm_data_file = ../msm_data.npz
co_TS_data_dir = ../
num_sample = 1
state_type = micro
```
