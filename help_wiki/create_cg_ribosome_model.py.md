**Table of contents**

[[_TOC_]]

#### 1. Introduction
This script creates the CG model[^1], including .psf, .top and .cor files, for those re-orientated subunits produced by [`fix_orein_50S_pdb.py`](fix_orein_50S_pdb.py) or [`fix_orein_60S_pdb.py`](fix_orein_60S_pdb.py).

| Required Module | Required Script | Required Software |
| ------ | ------ | ------ |
| [`parmed`](http://parmed.github.io/ParmEd/html/index.html) | None | None |

Source code can be found [here](https://git.psu.edu/yuj179/cg_simtk_protain_folding/-/blob/master/CG_ribosome_parameterization/create_cg_ribosome_model.py). A demo of this script can be found [here](https://git.psu.edu/yuj179/cg_simtk_protain_folding/-/tree/master/example/create_cg_ribosome_model).

#### 2. Syntax
```bash
create_cg_ribosome_model.py
  --pdbfile | -f <PDB.pdb> input pdb file
  --cg_protein_segid | -s <"SEGID LIST"> for the ribosomal proteins that will be flexible in simulation
  --cg_protein_residue_prefix | -r <"RES NAME PREFIX LIST"> for the flexible ribosomal proteins
  --outname | -o <OUT FILE NAME> for output pdb, top, psf and cor
  [--help | -h] Print help information
```
#### 3. Reference
[^1]: O’Brien, E. P., Christodoulou, J., Vendruscolo, M., & Dobson, C. M. (2012). Trigger factor slows co-translational folding through kinetic trapping while sterically protecting the nascent chain from aberrant cytosolic interactions. Journal of the American Chemical Society, 134(26), 10920-10932. https://doi.org/10.1021/ja302305u