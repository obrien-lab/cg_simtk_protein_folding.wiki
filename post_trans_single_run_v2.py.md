#### 1. Introduction
This script is used to run a single trajectory of post-translational folding. User can specify a simulation time limit or a threshold to control the termination of the post-translational folding. 
This is an updated version of [`post_trans_single_run.py`](post_trans_single_run.py). Compatible with the updated CSP code [`continuous_synthesis_v7.py`](continuous_synthesis_v7.py). Interactions between nascent chain and other molecules is enabled.

| Required Module | Required Script | Required Software |
| ------ | ------ | ------ |
| [`openmm`](http://openmm.org/)<br>[`parmed`](http://parmed.github.io/ParmEd/html/index.html)<br>[`mdtraj`](http://mdtraj.org/) | None | None |

Source code can be found [here](../blob/master/Post_translational_folding/post_trans_single_run_v2.py). Example input files can be found [here](https://github.com/obrien-lab/avoid-misfolding-into-non-covalent-lasso-entanglements-using-small-molecule-drugs).

#### 2. Syntax
```bash
post_trans_single_run_v2.py <psf file> <ncrst file> <prm file> <temperature> <# CPUs> <outname> <random seed> <simulation step> <secondary_structure_def> <Q_threshold> <native cor> [<use_gpu>] [<restraint radius>]
  <psf file> The psf file for your CG protein or protein-ligand complex.
  <ncrst file> The restart file for the protein (or protein-ligand) structure after dissociated from the ribosome. This includes coordinates and velocities.
               Alternatively, a Charmm cor file can also be read. A warning will be thrown out saying there is no velocities found, and then the velocities will be randomly assigned based on the temperature.
  <prm file> The OpenMM xml file of your force field.
  <temperature> Temperature in Kelvin for the simulation.
  <# CPUs> Number of CPU processors. If GPU is enabled, ppn will be automatically set as 1.
  <outname> The prefix for the output file name.
  <random seed> Integer random seed.
  <simulation step> Total simulation steps.
  <secondary_structure_def> Secondary structure definition file.
  <Q_threshold> The fraction of native contacts formed used as a threshold to terminate the simulation (>=)
  <native_cor> The native CG protein structure.
  [<use_gpu>] GPU device id. If use_gpu = -1 then use CPU platform. Default is -1.
  [<restraint radius>] Radius of the center-of-mass restraint between the protein and ligand. Ligand is restraint within this radius around the protein. Default 200 Angstrom.
```

#### 3. Example
To run a post-translation simulation for a protein or protein-ligand complex, you need to obtain the velocity and final protein (protein-ligand) structure saved in an `ncrst` file output from [continuous synthesis (v7)](continuous_synthesis_v7.py). Note that the timestep in the simulation is 0.015 ps. Frame saving frequency is 5000 steps.
- To run a post-translation simulation for DDLB with a ligand present on GPU platform for maxmum 66670000 steps (1000 ns):
```bash
post_trans_single_run_v2.py prot_l306.psf prot_l306_dissociation_final.ncrst ../setup/4c5c_9VD.xml 310 1 traj_1_1 2898139 66670000 ../setup/secondary_struc_defs.txt 1.1 ../setup/4c5c_model_clean_ca.cor 0 200
```
Here, to ensure that the simulation doesn't stop earilier than 1000 ns, we set Q_threshold = 1.1, where Q will never reach to this threshold as 0 <= Q <= 1.

