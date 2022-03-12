**Table of contents**

[[_TOC_]]

#### 1. Introduction
This script adds missing atoms and rotates/translates the subunits to a desired orientation for the 60S subunits of a *S. cerevisiae* ribosome fetched by [`gen_50S_pdb.py`](gen_50S_pdb.py).

| Required Module | Required Script | Required Software |
| ------ | ------ | ------ |
| [`parmed`](http://parmed.github.io/ParmEd/html/index.html)<br>[`pdbfixer`](https://github.com/openmm/pdbfixer) | None | None |

Source code can be found [here](https://git.psu.edu/yuj179/cg_simtk_protain_folding/-/blob/master/CG_ribosome_parameterization/fix_orein_60S_pdb.py). 

#### 2. Syntax
```bash
fix_orein_60S_pdb.py
  --pdbfile | -f <PDB.pdb> input pdb file
  [--help | -h] Print help information
```

#### 3. 60S subunit alignment
This script will align the position of Peptidyl Transferase Center (PTC, considered as 25S:A2971@N6) to origin, followed by aligning the exit tunnel (considered as the vector from 25S:A2971@N6 to L26:91@N) along x-axis and aligning the tails of A- and P-site tRNA (the vector from the centroid of AtR:76@ribose_ring to the centroid of PtR:76@ribose_ring) parallel with the y-axis.
