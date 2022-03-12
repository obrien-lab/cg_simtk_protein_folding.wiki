**Table of contents**

[[_TOC_]]

#### 1. Introduction
This script is used to run a single trajectory of post-translational folding. User can specify a walltime or a threshold to control the termination of the post-translational folding.

| Required Module | Required Script | Required Software |
| ------ | ------ | ------ |
| [`openmm`](http://openmm.org/)<br>[`parmed`](http://parmed.github.io/ParmEd/html/index.html)<br>[`mdtraj`](http://mdtraj.org/) | None | None |

Source code can be found [here](https://git.psu.edu/yuj179/cg_simtk_protain_folding/-/blob/master/Post_translational_folding/post_trans_single_run.py). A demo of this script can be found [here](https://git.psu.edu/yuj179/cg_simtk_protain_folding/-/tree/master/example/post_trans_single_run).

#### 2. Syntax
```bash
post_trans_single_run.py <psffile> <corfile> <prmfile> <temp> <ppn> <outname> <rand> <vecfile> <sim_step> <secondary_structure_def> <Q_threshold> <native_cor> [<use_gpu>]
  <psffile> The psf file for your CG protein.
  <corfile> The cor file for the protein structure after dissociated from the ribosome.
  <prmfile> The OpenMM xml file of your force field.
  <temp> Temperature in Kelvin for the simulation.
  <ppn> Number of CPU processors. If GPU is enabled, ppn will be automatically set as 1.
  <outname> The prefix for the output file name.
  <rand> Random seed.
  <vecfile> The velocities of the protein structure beads after dissociated from the ribosome.
  <sim_step> Total simulation steps.
  <secondary_structure_def> Secondary structure definition file.
  <Q_threshold> The fraction of native contacts formed used as a threshold to terminate the simulation (>=)
  <native_cor> The native CG protein structure.
  [<use_gpu>] GPU device id. If use_gpu = -1 then use CPU platform. Default is -1.
```

#### 3. Example
To run a post-translation simulation for a protein, you need to obtain the velocity file and final protein structure from [continuous synthesis](continuous_synthesis_v6.py). Note that the timestep in the simulation is 0.015 ps.
- To run a post-translation simulation for CAT III using 4 CPUs for maxmum 923515000 steps with a Q threshold 0.9028:
```bash
post_trans_single_run.py ../setup/3cla_m_clean_ca.psf prot_l213_dissociation_final.cor ../setup/3cla_m_clean_nscal1_fnn1_go_bt.xml 310 4 traj_1_1 7659569 prot_l213_dissociation_final.vel 923515000 ../setup/secondary_struc_defs.txt 0.9028 ../setup/3cla_m_clean_ca.cor
```
- To run a post-translation simulation for CAT III (PDBid 3cla) using the GPU (id 0) for maxmum 923515000 steps with a Q threshold 0.9028:
```bash
post_trans_single_run.py ../setup/3cla_m_clean_ca.psf prot_l213_dissociation_final.cor ../setup/3cla_m_clean_nscal1_fnn1_go_bt.xml 310 1 traj_1_1 7659569 prot_l213_dissociation_final.vel 923515000 ../setup/secondary_struc_defs.txt 0.9028 ../setup/3cla_m_clean_ca.cor 0
```
- To run a post-translation simulation for CAT III (PDBid 3cla) using the GPU (id 0) for maxmum 923515000 steps without early termination:
```bash
post_trans_single_run.py ../setup/3cla_m_clean_ca.psf prot_l213_dissociation_final.cor ../setup/3cla_m_clean_nscal1_fnn1_go_bt.xml 310 1 traj_1_1 7659569 prot_l213_dissociation_final.vel 923515000 ../setup/secondary_struc_defs.txt 1.0 ../setup/3cla_m_clean_ca.cor 0
```
- To run a post-translation simulation with walltime 1 day, set <sim_step> as a large number, set <Q_threshold> as 1.0 and submit your jobs with the walltime = 1 day.