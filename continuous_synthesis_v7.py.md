#### 1. Introduction
This script runs continuous synthesis protocol (CSP) for a CG protein on a CG ribosome. It also allows to simulate the system with small molecule present. Both CPU and CUDA platforms are supported.

| Required Module | Required Script | Required Software |
| ------ | ------ | ------ |
| [`openmm`](http://openmm.org/)<br>[`parmed`](http://parmed.github.io/ParmEd/html/index.html) | [`parse_cg_prm.py`](./parse_cg_prm.py)<br>[`ribosome_traffic`](./ribosome_traffic) | None |

Source code can be found [here](../blob/master/Continuous_synthesis_protocol/continuous_synthesis_v7.py). Example input files can be found [here](https://github.com/obrien-lab/avoid-misfolding-into-non-covalent-lasso-entanglements-using-small-molecule-drugs).

#### 2. Syntax
```bash
continuous_synthesis_v7.py
  --ctrlfile | -f <CSP.ctrl> Control file for continuous synthesis
  [--help | -h] Print help information
```
#### 3. Parameters in Control file
| Keywords | Type | Intepretation |
| ------ | ------ | ------ |
| use_gpu | 0 or 1 | Use CUDA platform to run CSP if equals 1; Use CPU platform to run CSP if equals 0 |
| tpn | int | Total number of CPU processors. <br>:warning: When you use GPU, `tpn = 1` will run trajectories one by one. Set *tpn* > 1 will run *tpn*/*ppn* trajectories simultaneously on *tpn*/*ppn* GPUs. Make sure the number of GPUs you request is identical to *tpn*/*ppn*. |
| ppn | int | Number of CPU processors used for each trajectory. <br>:warning: When you use GPUs, `ppn = 1` is recommonded. |
| start_traj_id | int | Trajetory ID to start with. This is used in naming the output files. |
| num_traj | int | Total number of CPS trajectories you want to run. |
| prot_psf | string | Path to the .psf file of your CG ptotein |
| prot_top | string | Path to the .top file of your CG ptotein |
| prot_param | string | Path to the .prm file of your CG ptotein |
| ribo_psf | string | Path to the .psf file of your CG ribosome or ribosome with ligand present |
| ribo_top | string | Path to the .top file of your CG ribosome or ribosome with ligand present |
| ribo_param | string | Path to the .prm file of your CG ribosome or ribosome with ligand present |
| starting_strucs | string | Path to the .cor file of your starting structure. This will be omitted if you want to restart CSP simulations. |
| start_nascent_chain_length | int | Starting nascent chain length. This will be omitted if you want to restart CSP simulations. |
| total_nascent_chain_length | int | Total nascent chain length. If *total_nascent_chain_length* < the actual protein length in .psf file then CPS will stop after this length; If *total_nascent_chain_length* > the actual protein length in .psf file then CPS will adjust it to be the actual protein length. |
| temp_prod | float | Temperature (in K) at which CSP simulation run |
| mrna_seq | string | Path to the file contains mRNA sequence of your protein |
| trans_times | string | Path to the file contains a table of *in vivo* intrinsic mean codon translation time (![equation](https://latex.codecogs.com/svg.image?\inline&space;\langle\tau^{\text{exp}}\rangle), in s) |
| uniform_ta | 0 or 1 | Use a uniform intrinsic mean codon translation time specified by *uniform_mfpt* if equals 1 and omitt *trans_times*. |
| uniform_mfpt | float | The uniform mean codon translation time (in s) will be used if `uniform_ta = 1`. It will be omitted if `uniform_ta = 0` |
| ribo_free_mask | string | The amber style mask syntax that selects a region of ribosome to be allowed to move during CSP. For example, selection block "L24 : 42 - 59" will select all atoms in resid 42 to 59 of segid L24. Use ":" to select residue number and "@" to select atom name. Use " - " to select a range of residues (space required) and "," to select multiple individual residue. Use "\|" to separate multiple selection blocks.<br>:warning: You must have the corresponding interaction parameters of this region setup in .prm file. |
| time_stage_1 | float | The *in vivo* mean dwell time (in s) of peptidyl transfer step |
| time_stage_2 | float | The *in vivo* intrinsic mean dwell time (in s) of A-site tRNA translocation step |
| ribosome_traffic | 0 or 1 | Consider ribosome traffic effect on the intrinsic mean translocation dwell time if equals 1; otherwise, CSP will use the intrinsic translation time. |
| initiation_rate | float | The translation initiation rate (in s<sup>-1</sup>) for estimating ribosome traffic effect. This will be omitted when `ribosome_traffic = 0` |
| scale_factor | float | The scaling factor (![equation](https://latex.codecogs.com/svg.image?\inline&space;\alpha)) used to convert the experimental time scale (*in vivo*, ![equation](https://latex.codecogs.com/svg.image?\inline&space;\tau^{\text{exp}}) in s) to simulation time scale (![equation](https://latex.codecogs.com/svg.image?\inline&space;\tau^{\text{sim}}) in ns) by ![equation](https://latex.codecogs.com/svg.image?\inline&space;\tau^{\text{sim}}&space;=&space;\frac{1}{\alpha}\tau^{\text{exp}}&space;\times&space;10^9). |
| x_eject | float | x-axis threshold (in &#8491;) to identify whether nascant chain has ejected (C terminal x coordinate > *x_eject*) from ribosome. |
| spherical_restraint_mask | string | The amber style mask syntax that selects molecules to be restained within a shpere. See `ribo_free_mask` for details. Default is an empty string. |
| spherical_restraint_center | string | [x, y, z] coordinates for spherical center in angstrom. Use the format "x y z", i.e., each number seperated by a space. Default "0 0 0". |
| spherical_restraint_radius | float | Spherical radius in angstrom. Default 100. |
| log_file | string | Path to the log file you want to create |
| restart | 0 or 1 | Switch to restart CSP at the last chain length that has been synthesized when equals 1. |

#### 4. Examples of Control file
- To run 3 CSP trajectories on a single GPU (run in series) with restart enabled. A ligand "LIG" is present in the system and restained within 100 Angstrom around the center \[160, 0, 0\]:
```
use_gpu = 1
tpn = 1
ppn = 1
num_traj = 3
prot_psf = setup/4c5c_model_clean_ca.psf
prot_top = setup/4c5c_model_clean_ca.top
prot_param = setup/4c5c_model_clean_nscal1_fnn1_go_bt.prm
ribo_psf = setup/50S_tRNA_cg_truncated_9VD.psf
ribo_top = setup/50S_tRNA_cg_9VD.top
ribo_param = setup/combine_ribo_L24_9VD_ep_1.0.prm
starting_strucs = setup/50S_tRNA_cg_truncated.cor
start_nascent_chain_length = 1
total_nascent_chain_length = 9999
temp_prod = 310
mrna_seq = setup/4c5c_mrna_sequence_slow.txt
trans_times = setup/Fluitt_ecoli_trans_time_310K_avg_16.5.txt
uniform_ta = 0
uniform_mfpt = 0.05
ribo_free_mask = L24 : 42 - 59 | LIG
time_stage_1 = 0.000340
time_stage_2 = 0.004201
ribosome_traffic = 1
initiation_rate = 0.083333
scale_factor = 4375901
x_eject = 60
spherical_restraint_mask = LIG
spherical_restraint_center = 160 0 0
spherical_restraint_radius = 100
log_file = info_1-3.log
restart = 1
start_traj_id = 1
```

#### 5. Basic theory
See the [wiki of the old version](continuous_synthesis_v6.py#5-basic-theory) for the basic theory of the CSP without ligand present.

We introduced energy terms for the nonbonding interactions between the ligand and the protein (or nascent chain, denoted as ![equation](https://latex.codecogs.com/svg.image?\inline&space;E_{tot}^{NC-L})) or the ribosome (![equation](https://latex.codecogs.com/svg.image?\inline&space;E_{tot}^{R-L})). These energy terms can be described as follows:

<img src="https://latex.codecogs.com/svg.image?\left\{\begin{matrix}E_{tot}^{NC-L}=\sum_{i\in\{NC\},j\in\{L\}}{\varepsilon_{ij}\left[\left(\frac{R_{ij}}{r_{ij}}\right)^{12}-2\left(\frac{R_{ij}}{r_{ij}}\right)^{6}\right]},\\E_{tot}^{R-L}=\sum_{i\in\{R\},j\in\{L\}}{\varepsilon_{ij}\left[13\left(\frac{R_{ij}}{r_{ij}}\right)^{12}-18\left(\frac{R_{ij}}{r_{ij}}\right)^{10}&plus;4\left(\frac{R_{ij}}{r_{ij}}\right)^{6}\right]}.\end{matrix}\right." title="equation" /> &nbsp;&nbsp;&nbsp;(Eq. 1)

For interactions between the ligand and the binding site residues, we adjusted ![equation](https://latex.codecogs.com/svg.image?\inline&space;\varepsilon_{ij}) to produce a reasonable binding affinity, while ![equation](https://latex.codecogs.com/svg.image?\inline&space;R_{ij}) was set to reproduce a predefined binding pose. For the interactions between the ligand and other protein residues, as well as those between the ligand and ribosome, we computed ![equation](https://latex.codecogs.com/svg.image?\inline&space;\varepsilon_{ij}) and ![equation](https://latex.codecogs.com/svg.image?\inline&space;R_{ij}) in the same manner as those in ![equation](https://latex.codecogs.com/svg.image?\inline&space;E_{tot}^{L-L}) (see ref. [[1]](#1) for details). No distance cutoff or switching function was applied to ![equation](https://latex.codecogs.com/svg.image?\inline&space;E_{tot}^{NC-L}), whereas the same distance cutoff and switching function were applied to ![equation](https://latex.codecogs.com/svg.image?\inline&space;E_{tot}^{L-L}) and ![equation](https://latex.codecogs.com/svg.image?\inline&space;E_{tot}^{R-L}) as those used in the [old model](continuous_synthesis_v6.py#5-basic-theory). All the other force field parameters in this model were taken from the [previous parameter set](continuous_synthesis_v6.py#5-basic-theory).

To improve the possibility of ligand binding, we restrained the ligand within a spherical boundary around the protein by applying the following potential:

<img src="https://latex.codecogs.com/svg.image?E_{sp}=\left\{\begin{matrix}K_{sp}\left(d-d_0\right)^2,&\textrm{if}\;d>d_0;\\0,&\textrm{if}\;d\leq&space;d_0;\\\end{matrix}\right." title="equation" /> &nbsp;&nbsp;&nbsp;(Eq. 2)

where ![equation](https://latex.codecogs.com/svg.image?\inline&space;K_{sp}) is the force constant and ![equation](https://latex.codecogs.com/svg.image?\inline&space;d_{0}) is the radius of the spherical boundary. For the co-translational simulations, ![equation](https://latex.codecogs.com/svg.image?\inline&space;d_{0}) is set to 100 Å and ![equation](https://latex.codecogs.com/svg.image?\inline&space;d) is set as the distance between an interaction site of the ligand and the spherical center, which is placed at the coordinate (160, 0, 0) Å in the system. 

Please see our publication [[1]](#1) for details of this simulation model.

#### 6. Reference
<a id="1">[1]</a>: Jiang Y, Deane CM, Morris GM, O’Brien EP (2024) It is theoretically possible to avoid misfolding into non-covalent lasso entanglements using small molecule drugs. PLOS Computational Biology 20(3): e1011901. https://doi.org/10.1371/journal.pcbi.1011901

