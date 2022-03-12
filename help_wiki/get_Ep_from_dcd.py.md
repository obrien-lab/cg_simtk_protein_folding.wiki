**Table of contents**

[[_TOC_]]

#### 1. Introduction
This script gets potential energies from a dcd trajectory using OpenMM for a [C&alpha; CG model](create_cg_protein_model.py#51-force-field-of-the-c%CE%B1-model).

| Required Module | Required Script | Required Software |
| ------ | ------ | ------ |
| [`openmm`](http://openmm.org/)<br>[`parmed`](http://parmed.github.io/ParmEd/html/index.html)<br>[`mdtraj`](http://mdtraj.org/) | None | None |

Source code can be found [here](https://git.psu.edu/yuj179/cg_simtk_protain_folding/-/blob/master/Analysis_protocol/get_Ep_from_dcd.py). 

#### 2. Syntax
```bash
python get_Ep_from_dcd.py 
  --psffile | -p <CG.psf> Charmm psf file for CG model
  --dcdfile | -c <CG.dcd> Charmm dcd file for CG model
  --xmlfile | -x <CG.xml> OpenMM force filed xml file for CG model
  --outfile | -o <Ep.dat> Output file name
  --mask | -m <MASK> Amber type atom mask for selection
```