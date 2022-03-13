#### 1. Introduction
This script runs continuous synthesis protocol (CSP) for a CG protein on a CG ribosome. Both CPU and CUDA platforms are supported.

| Required Module | Required Script | Required Software |
| ------ | ------ | ------ |
| [`openmm`](http://openmm.org/)<br>[`parmed`](http://parmed.github.io/ParmEd/html/index.html) | [`parse_cg_prm.py`](./parse_cg_prm.py)<br>[`ribosome_traffic`](./ribosome_traffic) | None |

Source code can be found [here](https://git.psu.edu/yuj179/cg_simtk_protain_folding/-/blob/master/Continuous_synthesis_protocol/continuous_synthesis_v6.py). A demo of this script can be found [here](https://git.psu.edu/yuj179/cg_simtk_protain_folding/-/tree/master/example/continuous_synthesis).

#### 2. Syntax
```bash
continuous_synthesis_v6.py
  --ctrlfile | -f <CSP.ctrl> Control file for continuous synthesis
  [--help | -h] Print help information
```
#### 3. Parameters in Control file
| Keywords | Type | Intepretation |
| ------ | ------ | ------ |
| use_gpu | 0 or 1 | Use CUDA platform to run CSP if equals 1; Use CPU platform to run CSP if equals 0 |
| tpn | int | Total number of CPU processors. <br>:warning: When you use GPU, `tpn = 1` will run trajectories one by one. Set *tpn* > 1 will run *tpn*/*ppn* trajectories simultaneously on *tpn*/*ppn* GPUs. Make sure the number of GPUs you request is identical to *tpn*/*ppn*. |
| ppn | int | Number of CPU processors used for each trajectory. <br>:warning: When you use GPUs, `ppn = 1` is recommonded. |
| num_traj | int | Total number of CPS trajectories you want to run. |
| prot_psf | string | Path to the .psf file of your CG ptotein |
| prot_top | string | Path to the .top file of your CG ptotein |
| prot_param | string | Path to the .prm file of your CG ptotein |
| ribo_psf | string | Path to the .psf file of your CG ribosome |
| ribo_top | string | Path to the .top file of your CG ribosome |
| ribo_param | string | Path to the .prm file of your CG ribosome |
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
| log_file | string | Path to the log file you want to create |
| restart | 0 or 1 | Switch to restart CSP at the last chain length that has been synthesized when equals 1. |

#### 4. Examples of Control file
- To run 10 CSP trajectories using 20 CPU processors (2 processors for each trajectory) with restart enabled:
```
use_gpu = 0
tpn = 20
ppn = 2
num_traj = 10
prot_psf = setup/3cla_m_clean_ca.psf
prot_top = setup/3cla_m_clean_ca.top
prot_param = setup/3cla_m_clean_nscal1_fnn1_go_bt.prm
ribo_psf = setup/50S_tRNA_cg_truncated.psf
ribo_top = setup/50S_tRNA_cg.top
ribo_param = setup/combine_ribo_L24_Yang.prm
starting_strucs = setup/50S_tRNA_cg_truncated.cor
start_nascent_chain_length = 1
total_nascent_chain_length = 999
temp_prod = 310
mrna_seq = setup/3cla_mrna_sequence_wt.txt
trans_times = setup/Fluitt_ecoli_trans_time_310K_avg_16.5.txt
uniform_ta = 0
uniform_mfpt = 0.05
ribo_free_mask = L24 : 42 - 59
time_stage_1 = 0.000340
time_stage_2 = 0.004201
ribosome_traffic = 1
initiation_rate = 0.083333
scale_factor = 4331293
x_eject = 60
log_file = info.log
restart = 1
```
- To run the above CSP simulation using 4 GPUs (CUDA platform) with 10 trajectories in total (4 jobs running simultaneously):
```
use_gpu = 1
tpn = 4
ppn = 1
num_traj = 10
prot_psf = setup/3cla_m_clean_ca.psf
prot_top = setup/3cla_m_clean_ca.top
prot_param = setup/3cla_m_clean_nscal1_fnn1_go_bt.prm
ribo_psf = setup/50S_tRNA_cg_truncated.psf
ribo_top = setup/50S_tRNA_cg.top
ribo_param = setup/combine_ribo_L24_Yang.prm
starting_strucs = setup/50S_tRNA_cg_truncated.cor
start_nascent_chain_length = 1
total_nascent_chain_length = 999
temp_prod = 310
mrna_seq = setup/3cla_mrna_sequence_wt.txt
trans_times = setup/Fluitt_ecoli_trans_time_310K_avg_16.5.txt
uniform_ta = 0
uniform_mfpt = 0.05
ribo_free_mask = L24 : 42 - 59
time_stage_1 = 0.000340
time_stage_2 = 0.004201
ribosome_traffic = 1
initiation_rate = 0.083333
scale_factor = 4331293
x_eject = 60
log_file = info.log
restart = 1
```

#### 5. Basic theory
##### 5.1 Force field for modeling Ribosome-nascent-chain (RNC) complex
In practice, the CG ribosome model was kept fixed, except the ribosomal protein L24 of the *E. coli* ribosome, which has a long loop that partially blocks the tunnel exit. We therefore use the [CG protein force field](create_cg_protein_model.py#51-force-field-of-the-c%CE%B1-model) to parameterize the *E. coli* ribosomal protein L24 and make the loop :42-59 flexible. The fixed part of the CG ribosome model has no intra-ribosome interactions but has interactions with the nascent chain (NC) and the flexible part of the ribosome.

The potential energy of the CG RNC model can be described as

<img src="https://latex.codecogs.com/svg.image?\inline&space;E_{\text{tot}}&space;=&space;E_{\text{tot}}^{\text{flex-flex}}&space;+&space;E_{\text{tot}}^{\text{flex-fixed}}&space;+&space;E_{\text{tot}}^{\text{R-NC}}&space;+&space;E_{\text{tot}}^{\text{NC-NC}}&space;&space;" title="equation" /> (Eq. 1)

where ![equation](https://latex.codecogs.com/svg.image?\inline&space;E_{\text{tot}}^{\text{flex-flex}}) represents the intra-ribosome interactions of the flexible part (e.g. ribosomal protein L24 of the *E. coli* ribosome); ![equation](https://latex.codecogs.com/svg.image?\inline&space;E_{\text{tot}}^{\text{NC-NC}}) represents the intra-NC interactions; ![equation](https://latex.codecogs.com/svg.image?\inline&space;E_{\text{tot}}^{\text{flex-fixed}}) represents the intra-ribosome interactions between the flexible part and the fixed part. All these three terms are using the [CG protein force field](create_cg_protein_model.py#51-force-field-of-the-c%CE%B1-model). ![equation](https://latex.codecogs.com/svg.image?\inline&space;E_{\text{tot}}^{\text{R-NC}}) represents the interactions between NC and the ribosome:

<img src="https://latex.codecogs.com/svg.image?\inline&space;E_{\text{tot}}^{\text{R-NC}}&space;=&space;E_{\text{bonding}}^{\text{R-NC}}&space;+&space;\sum_{i&space;\in&space;\{\text{R}\},j&space;\in&space;\{\text{NC}\}}\{\frac{q_i&space;q_j}{4&space;\pi&space;\varepsilon_0&space;\varepsilon_{\gamma}&space;r_{ij}}&space;\cdot&space;e^{-\frac{r_{ij}}{l_{\mathrm{D}}}}&space;+&space;\varepsilon_{ij}&space;[13(\frac{R_{ij}}{r_{ij}})^{12}-18(\frac{R_{ij}}{r_{ij}})^{10}+4(\frac{R_{ij}}{r_{ij}})^6]\}&space;&space;" title="equation" /> (Eq. 2)

where ![equation](https://latex.codecogs.com/svg.image?\inline&space;E_{\text{bonding}}^{\text{R-NC}}) is the bonding interaction between ribosome (P- or A-site tRNA) and NC. The remaining terms represents the nonbonding interactions which have the same formula with that in the [CG protein force field](create_cg_protein_model.py#51-force-field-of-the-c%CE%B1-model).

##### 5.2 Continuous synthesis
The on-ribosome protein synthesis process was simplified as containing three sub-steps at each time the nascent chain elongates, as shown in Figure 1: <br>
(1) the cognate aminoacyl tRNA (aa-tRNA) binds into the A-site; <br>
(2) the *l*-length nascent chain-tRNA complex (NC<sub>*l*</sub>-tRNA) at P-site and the aa-tRNA at A-site undergo the peptidyl transfer reaction catalyzed by PTC and then forms NC<sub>*l*+1</sub>-tRNA at A-site; <br>
(3) P-site tRNA is translocated to E-site and A-site tRNA is translocated to P-site, resulting the empty A-site waiting for the next aa-tRNA binding.

<img src="uploads/img/CSP_substeps.png" width="450">

**Figure 1**. Scheme diagram of the on-ribosome continuous synthesis process

The aa-tRNA molecule was modeled by adding an extra harmonic bond between the amino acid bead (CA) and the last nucleotide ribose bead (tRNA:76@R), which introduces extra angle and dihedral energy terms into the aa-tRNA bonding potential energy ![equation](https://latex.codecogs.com/svg.image?\inline&space;E_{\text{aa-tRNA}}^{\text{bonding}}) (Figure 2), resulting

<img src="https://latex.codecogs.com/svg.image?\inline&space;\begin{aligned}&space;E_{\text{aa-tRNA}}^{\text{bonding}}&space;&=&space;E_{\mathrm{bond}}&space;+&space;E_{\mathrm{angle}}&space;+&space;E_{\mathrm{dihedral}}\\&space;&=&space;K_{\mathrm{b}}&space;&space;(b-b_0&space;)^2+\sum_{i}K_{\mathrm{\theta}}(\theta_i-\theta_0&space;)^2+K_{\mathrm{\phi}}(\phi-\phi_0&space;)^2&space;\end{aligned}&space;&space;" title="equation" /> (Eq. 3)

where ![equation](https://latex.codecogs.com/svg.image?\inline&space;K_{\mathrm{b}}) is the bond force constant and set as 200 kcal/mol/&#8491;<sup>2</sup>; ![equation](https://latex.codecogs.com/svg.image?\inline&space;b) is the pseudo bond length between CA and tRNA:76@R; ![equation](https://latex.codecogs.com/svg.image?\inline&space;b_0) is the corresponding equilibrium pseudo bond length; ![equation](https://latex.codecogs.com/svg.image?\inline&space;K_{\mathrm{\theta}}) is the angle force constant and set as 25 kcal/mol/rad<sup>2</sup>; ![equation](https://latex.codecogs.com/svg.image?\inline&space;\theta_i) includes the angle of CA–tRNA:76@R–tRNA:76@PU2 and the angle of CA–tRNA:76@R–tRNA:76@P; ![equation](https://latex.codecogs.com/svg.image?\inline&space;\theta_0) is the corresponding equilibrium angle; ![equation](https://latex.codecogs.com/svg.image?\inline&space;K_{\mathrm{\phi}}) is the dihedral force constant and set as 25 kcal/mol/rad<sup>2</sup>; ![equation](https://latex.codecogs.com/svg.image?\inline&space;\phi) is the dihedral angle of plane CA–tRNA:76@R–tRNA:76@P and plane tRNA:76@R–tRNA:76@P–tRNA:76@PU2; ![equation](https://latex.codecogs.com/svg.image?\inline&space;\phi_0) is the corresponding equilibrium dihedral angle.

The NC<sub>*l*</sub>-tRNA molecule was modeled by adding an extra harmonic bond between the last amino acid bead (NC:*l*@CA) and tRNA:76@R, which introduces the same energy terms with ![equation](https://latex.codecogs.com/svg.image?\inline&space;E_{\text{aa-tRNA}}^{\text{bonding}}) when ![equation](https://latex.codecogs.com/svg.image?\inline&space;l&space;=&space;1). When ![equation](https://latex.codecogs.com/svg.image?\inline&space;l&space;>&space;1), this bond introduces an extra double-well angle energy terms into the ![equation](https://latex.codecogs.com/svg.image?\inline&space;E_{\text{NC}_l\text{-tRNA}}^{\text{bonding}}), resulting

<img src="https://latex.codecogs.com/svg.image?\inline&space;E_{\text{NC}_l\text{-tRNA}}^{\text{bonding}}&space;=&space;E_{\text{aa-tRNA}}^{\text{bonding}}&space;-&space;\frac{1}{\gamma}&space;\mathrm{ln}\{e^{-\gamma&space;[K_{\alpha}&space;(\theta-\theta_{\alpha})^2+\varepsilon_{\alpha}]}+e^{-\gamma&space;K_{\beta}&space;(\theta-\theta_{\beta})^2}&space;\}&space;&space;" title="equation" /> (Eq. 4)

where ![equation](https://latex.codecogs.com/svg.image?\inline&space;\theta) is the angle of NC:(*l*-1)@CA–NC:*l*@CA–tRNA:76@R.

The bonding interaction energy term ![equation](https://latex.codecogs.com/svg.image?\inline&space;E_{\text{bonding}}^{\text{R-NC}}) in Eq. 1 during synthesis at NC length *l* therefore can be calculated as

<img src="https://latex.codecogs.com/svg.image?\inline&space;E_{\text{bonding}}^{\text{R-NC}}&space;=&space;\left\{&space;\begin{array}{lr}&space;E_{\text{NC}_{l-1}\text{-tRNA}}^{\text{bonding}}(\text{P-site})&space;+&space;E_{\text{aa-tRNA}}^{\text{bonding}}(\text{A-site}),&space;&&space;\text{before&space;peptidyl&space;transfer}&space;\\[4mm]&space;E_{\text{NC}_{l}\text{-tRNA}}^{\text{bonding}}(\text{A-site}),&space;&&space;\text{before&space;translocation}&space;\\[4mm]&space;E_{\text{NC}_{l}\text{-tRNA}}^{\text{bonding}}(\text{P-site}),&space;&&space;\text{before&space;next&space;A-site&space;tRNA&space;binding}&space;&space;\end{array}&space;\right.&space;&space;" title="equation" /> (Eq. 5)

where (P-site) means the bonding energy associated with the P-site tRNA; and (A-site) means the bonding energy associated with the A-site tRNA . Note that ![equation](https://latex.codecogs.com/svg.image?\inline&space;E_{\text{NC}_{l-1}\text{-tRNA}}^{\text{bonding}}(\text{P-site})=0) when *l* = 1. There are no constraints added on the bond lengths in ![equation](https://latex.codecogs.com/svg.image?\inline&space;E_{\text{bonding}}^{\text{R-NC}}).

<img src="uploads/img/CSP_tRNA_FF.png" width="600">

**Figure 2**. Interaction terms introduced in aa-tRNA molecules

To setup a continuous synthesis simulation, we use the corresponding mRNA sequence of the protein to be synthesized, the truncated CG ribosome structure of the corresponding organism and the CG RNC force field with optimized ![equation](https://latex.codecogs.com/svg.image?\inline&space;n_{\text{scale}}) for this protein. The synthesis begins at the starting codon and ends at the termination codon. At each codon position, we obtain the initial RNC structure from the final structure at the previous codon position, followed by putting the new amino acid bead nearby the A-site tRNA:76@R. At each sub-step, an energy minimization is performed on the last 15 residues of the C-terminal of NC, as well as the new amino acid on A-site tRNA, followed by running a MD simulation for a time ![equation](https://latex.codecogs.com/svg.image?\inline&space;\tau^{\text{sim}}). At step 1, we connect the bond between the new amino acid and the A-site tRNA. At step 2, we connect the (*l*-1)th amino acid bead to the new amino acid at A-site tRNA and break the original bond between the (*l*-1)th amino acid bead and the P-site tRNA. At step 3, the *l*-length NC is covalently connected to the P-site tRNA and the empty A-site is modeled by excluding all the nonbonding interactions of A-site tRNA with other beads. The simulation time ![equation](https://latex.codecogs.com/svg.image?\inline&space;\tau^{\text{sim}}) at each step of each codon position is sampled from the exponential distribution with the expectation as ![equation](https://latex.codecogs.com/svg.image?\inline&space;\langle\tau^{\text{sim}}\rangle), which is converted from ![equation](https://latex.codecogs.com/svg.image?\inline&space;\langle\tau^{\text{exp}}\rangle).
The synthesis process will looks like:

<img src="uploads/img/ecoli_cont_synth_animation.gif" width="350">

**Figure 3**. Example synthesis process on an *E. coli* ribosome

Once the nascent chain is fully synthesized, the bond between NC:*l*@CA and tRNA:76@R is removed, as well as the corresponding bonding interaction energy terms. The nascent chain is ejected from the exit tunnel and then dissociated from the ribosome surface. We identify the complete dissociation as the minimum distance between the nascent chain and the ribosome surface keeps longer than 20 &#8491; for at least 750 ps. The final nascent chain structure can be used to study the off-ribosome post-translational folding.

Below is a video of the entire continuous synthesis process using this protocol for synthesizing Firfly luciferase (550 residue long) on the *E.coli* ribosome (time is shown in the experimental timescale):

![Example video of synthesizing Firfly luciferase on the E.coli ribosome](uploads/img/LUC_CSP.mp4)

The large subunit of ribosome is shown in silver; The tail of tRNA  is shown in orange; The nascent chain is represented as Cartoon and colored according to the secondary structures; The flexible region of ribosomal protein L24 is shown in green. Only the last frame of the trajectory for each NC length is shown in this video.



