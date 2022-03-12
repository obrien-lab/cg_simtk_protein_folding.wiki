**Table of contents**

[[_TOC_]]

#### 1. Introduction
This script backmaps the CG C&alpha; structure to its corresponding all-atom (AA) structure for a single chain.
<br>:warning: Make sure the reference all-atom pdb file has regular residue names and atom names. Note that some residue and atom names of the pdb files generated from simulation softewares (like Amber and Charmm) are usually changed, for example, HIS will be changed to HIE for Amber and O and OXT of C-terminal residue will be changed to OT1 and OT2 for Charmm. Users need to change those names back to regular before run this script. Otherwise, the output structure will have breoken backbone and missing residues/atoms. 

| Required Module | Required Script | Required Software |
| ------ | ------ | ------ |
| [`openmm`](http://openmm.org/)<br>[`parmed`](http://parmed.github.io/ParmEd/html/index.html)<br>[`mdtraj`](http://mdtraj.org/) | [`create_cg_protein_model.py`](create_cg_protein_model.py)<br>[`parse_cg_cacb_prm.py`](parse_cg_cacb_prm.py) | [`PD2`](https://github.com/jmacdona/pd2_public)<br>[`Pulchra`](http://cssb.biology.gatech.edu/skolnick/files/PULCHRA/index.html) |

Source code can be found [here](https://git.psu.edu/yuj179/cg_simtk_protain_folding/-/blob/master/Backmapping/backmap.py). A demo of this script can be found [here](https://git.psu.edu/yuj179/cg_simtk_protain_folding/-/tree/master/example/backmap).

:warning: In case that the user fail to install PD2, set `-p 1` to skip using PD2 and use only Pulchra to reconstruct backbone and sidechains. This code is only used for backmapping a single chain. Backmapping muliple chains in a single pdb file will automatically connect the termini across chains. User can save each chain into seperate pdb files and backmap for each.

#### 2. Syntax
```bash
backmap.py
  --aa_pdb | -i <xxx.pdb> initial pdb file used to create the target C-alpha CG protein
  --cg_pdb | -c <xxx.pdb> pdb file for the target C-alpha CG protein
  [--nproc | -n <NUM>] number of CPU processors used to run energy minimizations. Default 1.
  [--pulchra_only | -p <0 or 1>] Flag 1 to use pulchra for both backbone and sidechain
                                 reconstruction; 0 to use PD2 followed by pulchra. Default 0.
  [--help | -h] Print help information
```

#### 3. Basic theory
Based on the internal coordinates of the native structure, the CG beads that represent the side-chain center-of-mass are firstly built near the corresponding Cα beads. To refine the orientation of those newly-built side-chain center-of-mass beads, energy minimizations are then performed using the [Cα-SCM force field](create_cg_protein_model.py#52-force-field-of-the-c%CE%B1-sidechain-model)<sup>\[</sup>[^1]<sup>\]</sup> with all C&alpha; positions restrained. The backbone atoms are then rebuilt by PD2<sup>\[</sup>[^2]<sup>\]</sup> and the side-chain atoms were rebuilt by Pulchra<sup>\[</sup>[^3]<sup>\]</sup>. The final AA structure will be obtained after a further energy minimization in vacuum with all C&alpha; positions restrained by OpenMM<sup>\[</sup>[^4]<sup>\]</sup>. 

The entire procedure is summarized in Figure 1:

<img src="uploads/img/backmap_scheme.png" width="400">

**Figure 1**. Scheme diagram of the backmapping procedure

The backmapping procedure will looks like:

<img src="uploads/img/backmap_1.gif" width="300">&nbsp;&nbsp;&nbsp;&nbsp;<img src="uploads/img/backmap_2.gif" width="300">

**Figure 2**. Backmapping process of the native structure (left) and a disordered structure (right) of protein G (1GB1)

#### 4. References
[^1]: O'Brien, E. P., Ziv, G., Haran, G., Brooks, B. R., & Thirumalai, D. (2008). Effects of denaturants and osmolytes on proteins are accurately predicted by the molecular transfer model. Proceedings of the National Academy of Sciences, 105(36), 13403-13408. https://doi.org/10.1073/pnas.0802113105
[^2]: Moore, B. L., Kelley, L. A., Barber, J., Murray, J. W., & MacDonald, J. T. (2013). High–quality protein backbone reconstruction from alpha carbons using Gaussian mixture models. Journal of computational chemistry, 34(22), 1881-1889. https://doi.org/10.1002/jcc.23330
[^3]: Rotkiewicz, P., & Skolnick, J. (2008). Fast procedure for reconstruction of full‐atom protein models from reduced representations. Journal of computational chemistry, 29(9), 1460-1465. https://doi.org/10.1002/jcc.20906
[^4]: Eastman, P., Swails, J., Chodera, J. D., McGibbon, R. T., Zhao, Y., Beauchamp, K. A., ... & Wiewiora, R. P. (2017). OpenMM 7: Rapid development of high performance algorithms for molecular dynamics. PLoS computational biology, 13(7), e1005659. https://doi.org/10.1371/journal.pcbi.1005659