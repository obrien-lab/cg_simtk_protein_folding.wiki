**Table of contents**

[[_TOC_]]

#### 1. Introduction
This script is used to train collision diameters of CG ribosome beads from given ribosome structures (pdb files produced by [`gen_50S_pdb.py`](gen_50S_pdb.py)).

| Required Module | Required Script | Required Software |
| ------ | ------ | ------ |
| [`parmed`](http://parmed.github.io/ParmEd/html/index.html) | None | None |

Source code can be found [here](https://git.psu.edu/yuj179/cg_simtk_protain_folding/-/blob/master/CG_ribosome_parameterization/gen_ribosome_FF.py). 

#### 2. Syntax
```bash
gen_ribosome_FF.py
  --pdblist | -p <XXX YYY> input pdb file list
  [--help | -h] Print help information
```
#### 3. Basic theory
The interactions between rRNA beads (R) and the nascent chain beads (NC) are only non-bonding interactions that have the form
```math
E^{\text{R-NC}} = E_{\text{elec}}^{\text{R-NC}} + \sum{\varepsilon_{ij}[13(\frac{R_{ij}}{r_{ij}})^{12}-18(\frac{R_{ij}}{r_{ij}})^{10}+4(\frac{R_{ij}}{r_{ij}})^6]}, \tag{Eq. 1}
```
where $`R_{ij} = R_i + R_j`$. 

$`R_i`$ of the rRNA beads can be derived from the collision diameters $`R_i = 2^{-\frac{5}{6}} \sigma_i`$, where $`\sigma_i = 2\langle \bar{d}_{ij}(\text{R-NC})-\frac{1}{2}\sigma_j \rangle`$. $`\bar{d}_{ij}(\text{R-NC})`$ is the average minimum distance between the bead type *i* observed in the rRNA (tRNA) and bead type *j* observed in NC (collision diameter is $`\sigma_j`$) that can be measured by using high-resolution cryo-EM structures.