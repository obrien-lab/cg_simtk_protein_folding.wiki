**Table of contents**

[[_TOC_]]

#### 1. Introduction
This script is used to create the CG prtoein model .psf .top .cor and .prm files that can be used for MD simulations. Both C<sub>&alpha;</sub> model and C<sub>&alpha;</sub>-sidechain model are supported.
<br>:warning: Make sure `shared_files/` is located in the parent folder of `CG_protein_parameterization` (i.e., `../CG_protein_parameterization`).
<br>:warning: Make sure the input pdb file has no missing atoms/residues. For the input pdb file that has missing atoms/residues, user needs to predict the missing portions of the protein by using, for example, [Modeller](https://salilab.org/modeller/) prior to coarsen-grain it.
<br>:warning: Make sure the input pdb file has regular residue names and atom names. Note that some residue and atom names of the pdb files generated from simulation softewares (like Amber and Charmm) are usually changed, for example, HIS will be changed to HIE for Amber and O and OXT of C-terminal residue will be changed to OT1 and OT2 for Charmm. Users need to change those names back to regular before run this script. Otherwise, the output structure will have breoken backbone and missing residues/atoms. 
<br>:warning: For a very large protein, you may get an error from Parmed `RecursionError: maximum recursion depth exceeded in comparison`. To resolve this issue, increase the system recursion limit by changing the number in [line #10](https://git.psu.edu/yuj179/cg_simtk_protain_folding/-/blob/master/CG_protein_parameterization/create_cg_protein_model.py#L10) of the source code.

| Required Module | Required Script | Required Software |
| ------ | ------ | ------ |
| [`openmm`](http://openmm.org/)<br>[`parmed`](http://parmed.github.io/ParmEd/html/index.html) | None | [`Stride`](http://webclu.bio.wzw.tum.de/stride/) |

Source code can be found [here](https://git.psu.edu/yuj179/cg_simtk_protain_folding/-/blob/master/CG_protein_parameterization/create_cg_protein_model.py). A demo of this script can be found [here](https://git.psu.edu/yuj179/cg_simtk_protain_folding/-/tree/master/example/create_cg_protein_model).

#### 2. Syntax
```bash
create_cg_protein_model.py
  --ctrlfile | -f <model.ctrl> Control file for creating cg protein model
  [--help | -h] Print help information
```
#### 3. Parameters in Control file
| Keywords | Type | Intepretation |
| ------ | ------ | ------ |
| pdb | string | The pdb file (cif file is also supported) for the target protein that will be coarse grained. Multiple chains can be included in the pdb/cif file. |
| nscal | float | A uniform ![equation](https://latex.codecogs.com/svg.image?\inline&space;n_{\text{scal}}) value used to scale LJ potential well depth ![equation](https://latex.codecogs.com/svg.image?\inline&space;\varepsilon) for the native sidechain-sidechain interactions. Default is 1. <br>:warning: This value will be automatically set as 1 when the user specify the domain definition file in `domain_file` |
| fnn | float | A uniform scale factor used to scale the LJ vdW radii for the non-native interactions. Default is 1. |
| potential_name | string | The potential name used as the LJ potential well depth ![equation](https://latex.codecogs.com/svg.image?\inline&space;\varepsilon) for the native sidechain-sidechain interactions. <br>This value can be set as `mj` Miyazawa-Jernigan potentials[[1]](#1) or `bt` Betancourt-Thirumalai potentials[[2]](#2). Default is `mj`. |
| casm | 0 or 1 | Flag to use C<sub>&alpha;</sub> model (0) or C<sub>&alpha;</sub>-sidechain model (1). |
| domain_file | string | Path to the domain definition file of your CG ptotein, including the domain range, domain ![equation](https://latex.codecogs.com/svg.image?\inline&space;n_{\text{scal}}) values and interface ![equation](https://latex.codecogs.com/svg.image?\inline&space;n_{\text{scal}}) values. Default is none file specified and use the uniform ![equation](https://latex.codecogs.com/svg.image?\inline&space;n_{\text{scal}}) values in `nscal`. |
| ca_prefix | string | Prefix string for the name of the C<sub>&alpha;</sub> beads. Deault is 'A'. |
| sc_prefix | string | Prefix string for the name of the sidechain beads. Deault is 'B'. |

#### 4. Examples of Control file
- To create a C<sub>&alpha;</sub> model with ![equation](https://latex.codecogs.com/svg.image?\inline&space;n_{\text{scal}}=1.5) for the single-domain protein 1shf:
```
pdbfile = 1shf.pdb
nscal = 1.5
potential_name = bt
casm = 0 
```
- To create a C<sub>&alpha;</sub>-sidechain model with ![equation](https://latex.codecogs.com/svg.image?\inline&space;n_{\text{scal}}=1.5) for the single-domain protein 1shf:
```
pdbfile = 1shf.pdb
nscal = 1.5
potential_name = mj
casm = 1 
```
- To create a C<sub>&alpha;</sub> model for the multi-domain protein 4c5c:
```
pdbfile = 4c5c_model_clean.pdb
potential_name = bt
casm = 0
domain_file = domain_def.dat
```
- An example domain_def.dat for 4c5c:
```
domain = 1-84
domain = 85-110
domain = 184-306
domain = 111-183
scale factor = 1.1556
scale factor = 1.1556
scale factor = 1.1556
scale factor = 1.1556
scale factor = 2.1670
scale factor = 2.1670
scale factor = 1.2747
scale factor = 1.1556
scale factor = 2.1670
scale factor = 2.1670
```
The residue number must start from 1. The domain range must be consecutive. Scale factor must follow the order: domain 1, domain 2, ..., domain N, interface 1|2, interface 1|3, ..., interface 1|N, interface 2|3, ..., interface 2|N, ..., interface (N-1)|N.

#### 5. Basic theory
##### 5.1 Force field of the C<sub>&alpha;</sub> model
The C<sub>&alpha;</sub> model[[3]](#3) only has the C<sub>&alpha;</sub> beads that are located at the C<sub>&alpha;</sub> atom positions. It has the following potential function form:

![equation](https://latex.codecogs.com/svg.image?\begin{aligned}E_{\text{tot}}&space;&=&space;E_{\text{bond}}&space;&plus;&space;E_{\text{angle}}&space;&plus;&space;E_{\text{dihedral}}&space;&plus;&space;E_{\text{elec}}&space;&plus;&space;E_{\text{vdW}}\\&={\sum}_i&space;K_{\text{b}}&space;(b_i-b_0)^2&space;&plus;&space;{\sum}_i&space;-\frac{1}{\gamma}&space;\mathrm{ln}&space;\{e^{-\gamma&space;[K_{\alpha}&space;(\theta_i-\theta_{\alpha})^2&space;&plus;&space;\varepsilon_{\alpha}]}&space;&plus;&space;e^{-\gamma&space;[K_{\beta}&space;(\theta_i-\theta_{\beta})^2}&space;\}\\&&plus;{\sum}_i&space;{\sum}_{j=i}^4&space;K_{\text{D}_j}&space;[1&plus;\cos&space;(j\varphi_i-\delta_j)]&space;&plus;&space;{\sum}_{i,j}&space;\frac{q_iq_j}{4\pi\epsilon_0&space;\epsilon_{\gamma}&space;r_{ij}}&space;e^{-\frac{r_{ij}}{l_{\text{D}}}}\\&&plus;&space;{\sum}_{i,j}&space;\varepsilon_{ij}&space;[13(\frac{R_{ij}}{r_{ij}})^{12}-18(\frac{R_{ij}}{r_{ij}})^{10}&plus;4(\frac{R_{ij}}{r_{ij}})^6]\end{aligned}) (Eq.1)

where <img src="https://latex.codecogs.com/svg.image?\inline&space;K_{\text{b}}" title="https://latex.codecogs.com/svg.image?\inline K_{\text{b}}" /> is the bond force constant and equals 50 kcal/mol/Å<sup>2</sup>; <img src="https://latex.codecogs.com/svg.image?\inline&space;b_i" title="https://latex.codecogs.com/svg.image?\inline b_i" /> is the i-th pseudo bond length between two adjacent beads; <img src="https://latex.codecogs.com/svg.image?\inline&space;b_0" title="https://latex.codecogs.com/svg.image?\inline b_0" /> is the equilibrium pseudo bond length and set as 3.81 Å, which is the average distance between two adjacent C<sub>&alpha;</sub> atoms in the protein sequence; <img src="https://latex.codecogs.com/svg.image?\inline&space;\gamma" title="https://latex.codecogs.com/svg.image?\inline \gamma" />, <img src="https://latex.codecogs.com/svg.image?\inline&space;K_{\alpha}" title="https://latex.codecogs.com/svg.image?\inline K_{\alpha}" />, <img src="https://latex.codecogs.com/svg.image?\inline&space;\theta_{\alpha}" title="https://latex.codecogs.com/svg.image?\inline \theta_{\alpha}" />, <img src="https://latex.codecogs.com/svg.image?\inline&space;\varepsilon_{\alpha}" title="https://latex.codecogs.com/svg.image?\inline \varepsilon_{\alpha}" />, <img src="https://latex.codecogs.com/svg.image?\inline&space;K_{\beta}" title="https://latex.codecogs.com/svg.image?\inline K_{\beta}" /> and <img src="https://latex.codecogs.com/svg.image?\inline&space;\theta_{\beta}" title="https://latex.codecogs.com/svg.image?\inline \theta_{\beta}" /> are all constants of the double-well angle potential[[4]](#4), which is designed to capture conformational transitions between α-helix and β-sheet; <img src="https://latex.codecogs.com/svg.image?\inline&space;\theta_{i}" title="https://latex.codecogs.com/svg.image?\inline \theta_{i}" /> is the i-th angle of two adjacent pseudo bonds; <img src="https://latex.codecogs.com/svg.image?\inline&space;K_{\text{D}_j}" title="https://latex.codecogs.com/svg.image?\inline K_{\text{D}_j}" /> and <img src="https://latex.codecogs.com/svg.image?\inline&space;\delta_j" title="https://latex.codecogs.com/svg.image?\inline \delta_j" /> are the dihedral force constant and the phase at periodicity j, respectively; <img src="https://latex.codecogs.com/svg.image?\inline&space;\varphi_i" title="https://latex.codecogs.com/svg.image?\inline \varphi_i" /> is the i-th pseudo dihedral angle; <img src="https://latex.codecogs.com/svg.image?\inline&space;q_i" title="https://latex.codecogs.com/svg.image?\inline q_i" /> is the net charge of the i-th bead, which equals the net charge of the corresponding amino acid residue; <img src="https://latex.codecogs.com/svg.image?\inline&space;\epsilon_0" title="https://latex.codecogs.com/svg.image?\inline \epsilon_0" /> and <img src="https://latex.codecogs.com/svg.image?\inline&space;\epsilon_{\gamma}" title="https://latex.codecogs.com/svg.image?\inline \epsilon_{\gamma}" /> is the dielectric constants of vacuum and water, respectively; <img src="https://latex.codecogs.com/svg.image?\inline&space;l_{\text{D}}" title="https://latex.codecogs.com/svg.image?\inline l_{\text{D}}" /> is the Debye length and set as 10 Å; <img src="https://latex.codecogs.com/svg.image?\inline&space;\varepsilon_{ij}" title="https://latex.codecogs.com/svg.image?\inline \varepsilon_{ij}" /> and <img src="https://latex.codecogs.com/svg.image?\inline&space;R_{ij}" title="https://latex.codecogs.com/svg.image?\inline R_{ij}" /> are the well depth and the vdW radius respectively in the LJ 12-10-6 potential[[5]](#5), which takes into account of desolvation barriers, of the interaction between beads i and j and <img src="https://latex.codecogs.com/svg.image?\inline&space;r_{ij}" title="https://latex.codecogs.com/svg.image?\inline r_{ij}" /> is their distance. The 1-4 nonbonding interactions were included in our model. The nonbonding interactions were smoothly switched to zero starting at the distance of 18 Å and ending at 20 Å. Constraints on all the bond lengths are performed in the C<sub>&alpha;</sub> model simulation.

Parameters $`\varepsilon_{ij}`$ and $`R_{ij}`$ were set according to the interaction types. For the beads that have native contacts, $`\varepsilon_{ij} = \varepsilon_{ij}^{\text{HB}} + n_{\text{scal}} \cdot \varepsilon_{ij}^{\text{SC-SC}} + \varepsilon_{ij}^{\text{BB-SC}}`$, where the hydrogen bond (HB) contact well depth $`\varepsilon_{ij}^{\text{HB}}`$ was set as 0.75 kcal/mol for a single HB contact and 1.5 kcal/mol for multiple HB contacts; the sidechain-sidechain (SC-SC) interaction well depth $`\varepsilon_{ij}^{\text{SC-SC}}`$ was set as the Betancourt−Thirumalai statistical potential[[2]](#2) and then scaled by a multiplicative factor $`n_{\text{scal}}`$ to achieve a realistic native-state stability for the particular protein; the backbone-sidechain (BB-SC) interaction well depth $`\varepsilon_{ij}^{\text{BB-SC}}`$ was set as 0.37 kcal/mol. All the native contacts were identified for the residue pairs that are separated by no less than 2 residues within the native structure. The native HB contacts were identified by `Stride`. The native SC-SC contacts and BB-SC contacts were identified by collecting those contacts where the minimum contact distance is less than 4.5 Å. The value of $`R_{ij}`$ for a native contact was set as the native distance between beads i and j. For the non-native contacts, to make the interaction mostly repulsive, we used $`\varepsilon_{ij} = \sqrt{\varepsilon_i \cdot \varepsilon_j}`$ and $`R_{ij} = R_i + R_j`$, where $`\varepsilon_i`$ was set as 0.000132 kcal/mol and $`R_i`$ was set as the non-native collision diameter $`\sigma_i`$ of beads i multiplied by $`2^{\frac{1}{6}}`$ and divided by 2. The collision diameters were calculated as the minimum non-native contact distance within the protein’s native structure.

##### 5.2 Force field of the C<sub>&alpha;</sub>-sidechain model
The C<sub>&alpha;</sub>-sidechain model[[6]](#6) has the C<sub>&alpha;</sub> beads that are located at the C<sub>&alpha;</sub> atom positions, as well as the sidechain beads that are located at the sidechain center of mass. It has the following potential function form:
```math
\begin{aligned}
E_{\text{tot}} &= E_{\text{bond}} + E_{\text{angle}} + E_{\text{dihedral}} + E_{\text{improper}} + E_{\text{elec}} + E_{\text{vdW}}\\
&={\sum}_i K_{\text{b}} (b_i-b_0)^2 + {\sum}_i K_{\text{a}} (\theta_i-\theta_0)^2 + {\sum}_i {\sum}_{j=1,3} K_{\text{D}_j} [1+\cos (j\varphi_i-\delta_j)]\\
&+{\sum}_i K_{\text{Ch}} (\psi_i-\psi_0)^2 + {\sum}_{i,j} \frac{q_iq_j}{4\pi\epsilon_0 \epsilon_{\gamma} r_{ij}} e^{-\frac{r_{ij}}{l_{\text{D}}}}\\
&+ {\sum}_{i,j} \varepsilon_{ij} [13(\frac{R_{ij}}{r_{ij}})^{12}-18(\frac{R_{ij}}{r_{ij}})^{10}+4(\frac{R_{ij}}{r_{ij}})^6]
\end{aligned}
\tag{Eq. 2}
```
where $`K_{\text{b}}`$ is the bond force constant and equals 50 kcal/mol/Å<sup>2</sup>; $`b_i`$ is the pseudo bond length between two bonded beads ($`\text{C}_{\alpha,\ i}-\text{C}_{\alpha,\ i+1}`$ or $`\text{C}_{\alpha,\ i}-\text{SC}_{i}`$); $`b_0`$ is the equilibrium pseudo bond length; $`K_{\text{a}}`$ is the angle force constant and equals 30 kcal/mol/Å<sup>2</sup>; $`\theta_i`$ is the pseudo angle ($`\text{C}_{\alpha,\ i-1}-\text{C}_{\alpha,\ i}-\text{C}_{\alpha,\ i+1}`$, $`\text{C}_{\alpha,\ i-1}-\text{C}_{\alpha,\ i}-\text{SC}_{i}`$ or $`\text{SC}_{i}-\text{C}_{\alpha,\ i}-\text{C}_{\alpha,\ i+1}`$); $`\theta_0`$ is the equilibrium pseudo angle obtained from the native structure; $`K_{\text{D}_j}`$ and $`\delta_j`$ are the dihedral force constant and the phase (obtained from the native structure) at periodicity j, respectively; $`\varphi_i`$ is the pseudo backbone dihedral angle ($`\text{C}_{\alpha,\ i}-\text{C}_{\alpha,\ i+1}-\text{C}_{\alpha,\ i+2}-\text{C}_{\alpha,\ i+3}`$); $`K_{\text{Ch}}`$ is the improper dihedral force constant; $`\psi_i`$ is the pseudo improper dihedral angle ($`\text{C}_{\alpha,\ i}-\text{C}_{\alpha,\ i-1}-\text{C}_{\alpha,\ i+1}-\text{SC}_{i}`$); $`\psi_0`$ is the equilibrium pseudo improper dihedral angle obtained from the native structure; $`q_i`$ is the net charge of the i-th bead, which equals the net charge of the corresponding amino acid residue; $`\epsilon_0`$ and $`\epsilon_{\gamma}`$ is the dielectric constants of vacuum and water, respectively; $`l_{\text{D}}`$ is the Debye length and set as 10 Å; $`\varepsilon_{ij}`$ and $`R_{ij}`$ are the well depth and the vdW radius respectively in the LJ 12-10-6 potential[[5]](#5), which takes into account of desolvation barriers, of the interaction between beads i and j and $`r_{ij}`$ is their distance. The 1-4 nonbonding interactions were included in our model. The nonbonding interactions were smoothly switched to zero starting at the distance of 18 Å and ending at 20 Å. Constraints on all the bond lengths are performed in the C<sub>&alpha;</sub>-sidechain model simulation.

Parameters $`\varepsilon_{ij}`$ and $`R_{ij}`$ were set according to the interaction types, similar with the C<sub>&alpha;</sub> model but not sum up to a single energy term. For the C<sub>&alpha;</sub> beads that have native hydrogen bond contacts, $`\varepsilon_{ij} = \varepsilon_{ij}^{\text{HB}}`$ and $`R_{ij}`$ was set as the native distance; For the sidechain (SC) beads that have native contacts, $`\varepsilon_{ij} = n_{\text{scal}} \cdot \varepsilon_{ij}^{\text{SC-SC}}`$, where $`\varepsilon_{ij}^{\text{SC-SC}}`$ was set as the Miyazawa-Jernigan potential[[1]](#1), and $`R_{ij}`$ was set as the native distance; For the sidechain bead and C<sub>&alpha;</sub> bead that have native contacts, $`\varepsilon_{ij} = \varepsilon_{ij}^{\text{BB-SC}}`$ and $`R_{ij}`$ was set as the native distance; All the native contacts were identified for the residue pairs that are separated by no less than 2 residues within the native structure. The native HB contacts were identified by `Stride`. The native SC-SC contacts and BB-SC contacts were identified by collecting those contacts where the minimum contact distance is less than 4.5 Å. The value of $`R_{ij}`$ for a native contact was set as the native distance between beads i and j. For the non-native contacts, to make the interaction mostly repulsive, we used $`\varepsilon_{ij} = \sqrt{\varepsilon_i \cdot \varepsilon_j}`$ and $`R_{ij} = R_i + R_j`$, where $`\varepsilon_i`$ was set as 1e-12 kcal/mol and $`R_i`$ was set as 20 Å for C<sub>&alpha;</sub> beads and 10 times of the vdw radius of sidechains for SC beads.

#### 6. References
<a id="1">[1]</a>: Miyazawa, S., & Jernigan, R. L. (1999). Self‐consistent estimation of inter‐residue protein contact energies based on an equilibrium mixture approximation of residues. Proteins: Structure, Function, and Bioinformatics, 34(1), 49-68. https://doi.org/10.1002/(SICI)1097-0134(19990101)34:1%3C49::AID-PROT5%3E3.0.CO;2-L

<a id="2">[2]</a>: Betancourt, M. R., & Thirumalai, D. (1999). Pair potentials for protein folding: choice of reference states and sensitivity of predicted native states to variations in the interaction schemes. Protein science, 8(2), 361-369. https://doi.org/10.1110/ps.8.2.361

<a id="3">[3]</a>: O’Brien, E. P., Christodoulou, J., Vendruscolo, M., & Dobson, C. M. (2012). Trigger factor slows co-translational folding through kinetic trapping while sterically protecting the nascent chain from aberrant cytosolic interactions. Journal of the American Chemical Society, 134(26), 10920-10932. https://doi.org/10.1021/ja302305u

<a id="4">[4]</a>: Best, R. B., Chen, Y. G., & Hummer, G. (2005). Slow protein conformational dynamics from multiple experimental structures: the helix/sheet transition of arc repressor. Structure, 13(12), 1755-1763. https://doi.org/10.1016/j.str.2005.08.009

<a id="5">[5]</a>: Karanicolas, J., & Brooks III, C. L. (2002). The origins of asymmetry in the folding transition states of protein L and protein G. Protein Science, 11(10), 2351-2361. https://doi.org/10.1110/ps.0205402

<a id="6">[6]</a>: O'Brien, E. P., Ziv, G., Haran, G., Brooks, B. R., & Thirumalai, D. (2008). Effects of denaturants and osmolytes on proteins are accurately predicted by the molecular transfer model. Proceedings of the National Academy of Sciences, 105(36), 13403-13408. https://doi.org/10.1073/pnas.0802113105