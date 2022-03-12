**Table of contents**

[[_TOC_]]

#### 1. Introduction
An automated script to setup post-translation simulations after countinuous synthesis running on PSU ACI CPU clusters.

| Required Module | Required Script | Required Software |
| ------ | ------ | ------ |
| None | [`parse_cg_prm.py`](parse_cg_prm.py)<br>[`post_trans_single_run.py`](post_trans_single_run.py) | None |

Source code can be found [here](https://git.psu.edu/yuj179/cg_simtk_protain_folding/-/blob/master/Post_translational_folding/PTP_setup.pl). 

#### 2. Syntax
```bash
  perl PTP_setup.pl 
    --cspdir | -d <DIR> for continuous synthesis 
    --pdbname | -p <XXX> used in CG model creation
    --temp | -t <temperature> used for MD simulation
    --exp_time | e <seconds> for simulation
    --Q_th | -q <Threshold of Q> to determine folding status
    [--type | -m <mutant type>] Default 'wild'
    [--allocation | -A <Allocation> for job to run] Default 'cyberlamp'
    [--ppn | -n <number of CPUs> for each trajectory] Default 1.
    [--start_traj_idx | -b <Start traj idx>] Default 1.
    [--end_traj_idx | -l <End traj idx>] Default 1.
    [--rep_per_traj | -j <Num of replicas for each traj>] Default 1.
    [--start_rep_idx | -s <Start replica index for each traj>] Default 1.
    [--help | -h]
```

#### 3. Example
- To submit a jobs for post-translational simulations of slow mutant CAT III (3cla) from countinuous synthesis trajectory id 51 to 100 with 10 replicas for each and run for 60 s at 310 K without early termination on Cyberlamp cluster with 1 CPU core for each trajectory
```bash
PTP_setup.pl -d ../../../continuous_synthesis/slowest_mutant/1-100/ -p 3cla -t 310 -e 60 -q 1.0 -m slow -n 1 -j 10 -s 1 -b 51 -l 100 -A cyberlamp
```