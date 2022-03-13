#### 1. Introduction
This script assigns the metastable states on the post-translational trajectories and generates the visualization for the representative structures.
- This script will generate a data file `msm_data.npz` that contains the keys `dtrajs`: discrete trajectories of k-means clusters; `center`: clusters centers; `eigenvalues_list`: eigenvalues of the transition matrix; `meta_dtrajs`: discrete trajectories of metastable states; `coarse_state_centers`: metastable state centers; `meta_dist`: microstates distribustions within a metastable state; `meta_set`: cluster indices of each metastable states; `meta_samples`: trajectory index and frame index of each representative structure. 
- It will also create a `.dcd` trajectory of the representative structures of all the metastable states. In addition, a folder named `state_struct` will be created and the backmapped all-atom structure of the first representative structure of each metastable state, as well as the corresponding `vmd tcl` script for visualization, are saved in this folder. Use `vmd -e vmd_*.tcl` to visualize the representative structures.

:warning: Must have the `.npy` files of the order parameters created by [`get_post_trans_order_parameters.py`](./get_post_trans_order_parameters.py) presented in the directory.

| Required Module | Required Script | Required Software |
| ------ | ------ | ------ |
| [`mdtraj`](http://mdtraj.org/)<br>[`parmed`](http://parmed.github.io/ParmEd/html/index.html)<br>[`pyemma`](http://emma-project.org/latest/)<br>[`msmtools`](https://msmtools.readthedocs.io/en/latest/) | [`backmap.py`](./backmap.py) | None |

Source code can be found [here](../blob/master/Analysis_protocol/build_post_trans_kinetic_model.py). 

#### 2. Syntax
```bash
build_post_trans_kinetic_model.py
  --ctrlfile | -f <msm.ctrl> Control file for kinetic model building
  [--help | -h] Print help information
```
#### 3. Parameters in Control file
| Keywords | Type | Intepretation |
| ------ | ------ | ------ |
| end_t | float | The end time (in seconds) for the Master equation model estimation. Default is 60 s. |
| dt | float | Time step (in nanoseconds) of the CG simulation. Default is 0.000015 ns. |
| nsave | int | Number of steps of saving one frame in the trajectory. Default is 5000. |
| alpha | float | The scaling factor (![equation](https://latex.codecogs.com/svg.image?\inline&space;\alpha)) used to convert the experimental time scale (*in vivo*, ![equation](https://latex.codecogs.com/svg.image?\inline&space;\tau^{\text{exp}}) in s) to simulation time scale (![equation](https://latex.codecogs.com/svg.image?\inline&space;\tau^{\text{sim}}) in ns) by ![equation](https://latex.codecogs.com/svg.image?\inline&space;\tau^{\text{sim}}&space;=&space;\frac{1}{\alpha}\tau^{\text{exp}}&space;\times&space;10^9). Default is 4331293.0. |
| n_traj | int | Total number of co-translational trajectories for each mutant. Default is 100. |
| mutant_type_list | list of string | Name of the mutants. Must be seperated by a white space. Default is 'fast slow'. |
| n_cluster | int | Number of k-means clusters to group. Default is 400. |
| stride | int | Stride of reading trajectory frame when clustring by k-means. Default is 10. |
| n_large_states | int | Maximum number of metastable states to be assigned for the largest connective subgraph. Default is 10. |
| n_small_states | int | Maxumum number of metastable states to be assigned for the rest subgraph (non-connective). Default is 2. |
| lag_t | int | Lag frame for building the markov state model when assigning the metastable states. Default is 1. |
| start_idx | int | Start trajectory index of replicated trajectories. Default is 1.  |
| end_idx | int | End trajectory index of replicated trajectories. Default is 10. |
| sample_size | int | Number of representative structures to be sampled for each metastable state. Default is 5. |
| native_AA_pdb | string | Absolute path to the all-atom native pdb file of the CG protein for backmapping. |
| prefix_dir | string | Absolute path to the directory that contains the `continuous_synthesis/` and `post_translation/` folders. |
| visualiz_threshold | float | The threshold of G value to determine whether or not to generate the entanglement visualiztion in the `vmd tcl` scripts. Default is 0.02 (recommended). |
| if_cluster | 0 or 1 | 1: Run k-means clustering; 0: Skip running k-means clustering and read cluster data from `msm_data.npz`. (Must have this file created.) Default is 1. |
| if_visualize | 0 or 1 | 1: Backmap and Generate the `vmd tcl` scripts to visualize the first representative structure of each metastable states; 0: Skip backmapping and generating the `vmd tcl` scripts. Default is 1. |
| if_sample | 0 or 1 | 1: Sample the trajetories to get representative structures; 0: Skip sampling the representative structures and read the representative structure data from `msm_data.npz`. (Must have this file created.) Default is 1. |

#### 4. Example of Control file
```
end_t = 10
dt = 0.000015
nsave = 5000
alpha = 4331293.0
n_traj = 50
mutant_type_list = fast slow
n_cluster = 400
stride=10
n_large_states = 4
n_small_states = 2
lag_t = 1
start_idx = 1
end_idx = 10
sample_size = 5
native_AA_pdb = /storage/home/yuj179/mygroup/screening_2nd/4kjk/reaction_combine/setup/4kjk_model_clean.pdb
prefix_dir = /storage/home/yuj179/mygroup/screening_2nd/4kjk/
visualiz_threshold = 0.02
if_cluster = 1
if_visualize = 1
if_sample = 1
```

#### 5. Workflow

![workflow](https://mermaid.ink/svg/pako:eNp9kd1OwzAMhV_FytUQ6wsUCWlrEVeInyFu1gmZxGvD8lM56RCse3fcaUjcwEUkK_7OOXZyUDoaUqVqGfsOnuurJgAs1vdsiKFHRk-ZOMHjK-oMGAzcbqAorsdd4QlDAu2GJIQN7QjLWW2TZlFAZnwnnSNbShC34K3mmDJmShdTxHLyuEPexT2crsHLIE5sTiEPVbW4HKH6x5AyivDNEfyyrSbbFfrenQaqZ0_UMyUKgtj9hPKg88BnvJ7wF5sGdPZLiBhGuFkvnCswRw_8lxg-bO5gaoTWkZciQWfbzsnJZDZqrjyxR2vkaQ9TUqNyJ2CjSikNbXFwuVFNOAo69EYWuDFWtlPlFl2iucIhx9Vn0KqUVPqBaovyU_5MHb8B3Z-gEg)



