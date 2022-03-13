#### 1. Introduction
This script assigns the metastable states on the co-translational trajectories and generate the visualization of the representative structures.
- This script will generate a data file `msm_data.npz` that contains the keys `dtrajs`: discrete trajectories of k-means clusters; `center`: clusters centers; `eigenvalues_list`: eigenvalues of the transition matrix; `meta_dtrajs`: discrete trajectories of metastable states; `meta_set`: cluster indices of each metastable states and `meta_samples`: trajectory index and frame index of each representative structure. 
- It will also create a folder named `state_struct`. The backmapped all-atom structure of the first representative structure of each metastable state, as weel as the corresponding `vmd tcl` script for visualization, are saved in this folder.

:warning: Must have the `.npy` files of the order parameters created by [`get_co_trans_order_parameters.py`](./get_co_trans_order_parameters.py) presented in the directory.

| Required Module | Required Script | Required Software |
| ------ | ------ | ------ |
| [`mdtraj`](http://mdtraj.org/)<br>[`parmed`](http://parmed.github.io/ParmEd/html/index.html)<br>[`pyemma`](http://emma-project.org/latest/)<br>[`msmtools`](https://msmtools.readthedocs.io/en/latest/) | [`backmap.py`](./backmap.py) | None |

Source code can be found [here](../blob/master/Analysis_protocol/build_co_trans_kinetic_model.py). 

#### 2. Syntax
```bash
build_post_trans_kinetic_model.py
  --ctrlfile | -f <msm.ctrl> Control file for kinetic model building
  [--help | -h] Print help information
```
#### 3. Parameters in Control file
| Keywords | Type | Intepretation |
| ------ | ------ | ------ |
| NCL_div | list of int | The division of nascent chain lengths. Must contain the starting length of each block, as well as the end length of the last block. |
| n_traj | int | Total number of trajectories for each mutant. Default is 100. |
| mutant_type_list | list of string | Name of the mutants. Must be seperated by a white space. Default is 'fast slow'. |
| n_cluster | int | Number of k-means clusters to group. Default is 200. |
| stride | int | Stride of reading trajectory frame when clustring by k-means. Default is 10. |
| n_large_states | int | Maximum number of metastable states to be assigned for the largest connective subgraph. Default is 3. |
| n_small_states | int | Maxumum number of metastable states to be assigned for the rest subgraph (non-connective). Default is 2. |
| lag_t | int | Lag frame for building the markov state model when assigning the metastable states. Default is 1. |
| start_idx | int | Start trajectory index of replicated trajectories. Default is 1.  |
| end_idx | int | End trajectory index of replicated trajectories. Default is 10. |
| sample_size | int | Number of representative structures to be sampled for each metastable state. Default is 5. |
| ribo_psf | string | Path to the CG ribosome psf file that was used to run CSP. |
| ribo_cor | string | Path to the CG ribosome cor file that was used to run CSP. |
| native_AA_pdb | string | Path to the all-atom native pdb file of the CG protein for backmapping. |
| prefix_dir | string | Absolute path to the directory that contains the `continuous_synthesis/` and `post_translation/` folders. |
| visualiz_threshold | float | The threshold of G value to determine whether or not to generate the entanglement visualiztion in the `vmd tcl` scripts. Default is 0.01 (recommended). |
| if_cluster | 0 or 1 | 1: Run k-means clustering; 0: Skip running k-means clustering and read cluster data from `msm_data.npz`. (Must have this file created.) Default is 1. |
| if_visualize | 0 or 1 | 1: Backmap and Generate the `vmd tcl` scripts to visualize the first representative structure of each metastable states; 0: Skip backmapping and generating the `vmd tcl` scripts. Default is 1. |
| if_sample | 0 or 1 | 1: Sample the trajetories to get representative structures; 0: Skip sampling the representative structures and read the representative structure data from `msm_data.npz`. (Must have this file created.) Default is 1. |

#### 4. Example of Control file
```
NCL_div = 1 81 150
n_traj = 50
mutant_type_list = fast slow
n_cluster_per_div = 200
stride=10
n_large_states = 3
n_small_states = 2
lag_t = 1
sample_size = 5
ribo_psf = /storage/home/yuj179/mygroup/ribosome/Ecoli/add_tRNA/4v9d_cg/truncate/50S_tRNA_cg.psf
ribo_cor = /storage/home/yuj179/mygroup/ribosome/Ecoli/add_tRNA/4v9d_cg/truncate/50S_tRNA_cg_mod_PtRR.cor
native_AA_pdb = /storage/home/yuj179/mygroup/screening/gen_parameter/4kjk/4kjk_model.pdb
prefix_dir = /storage/home/yuj179/mygroup/screening_2nd/4kjk/
visualiz_threshold = 0.01
if_cluster = 1
if_visualize = 1
if_sample = 1
```

#### 5. Workflow

![workflow](https://mermaid.ink/svg/pako:eNp9kc1OwzAMgF_FymmI9QWKhLS1EyfEzxCXdQfTeG1YfionGYJ17447DYkLHCJZ8efPdnJUbdCkStUxDj281DeNB1hsHlgTw4CMjhJxhCdAr-FuC0VxO-4LR-gjtDZHyRrfjbCc1Sa2LDQkxndqU2BDEcIOnGk5xISJ4tWkX06Oe-R9OMD5GpwMYUVzbvJYVYvrEap_hJRQCt8swS9tNWnX6AZ7HqiePdPAFMkLYg4TyrlNmS94PeGvJma05kuI4EdYbRbWFpiCA_6rGD5M6mFK-M6SkyBCb7reykmkt2quHLFDo-VZj1OnRqVewEaVEmraYbapUY0_CZoHLQustJHtVLlDG2muMKew_vStKqUr_UC1Qfkld6FO3yOVnns)



