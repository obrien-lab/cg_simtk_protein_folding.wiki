**Table of contents**

[[_TOC_]]

#### 1. Introduction
This script converts the Charmm parameter .prm file of a C&alpha;-sidechain model to a OpenMM parameter .xml file.

| Required Module | Required Script | Required Software |
| ------ | ------ | ------ |
| `lxml`<br>[`parmed`](http://parmed.github.io/ParmEd/html/index.html) | None | None |

Source code can be found [here](https://git.psu.edu/yuj179/cg_simtk_protain_folding/-/blob/master/Backmapping/parse_cg_cacb_prm.py). A demo of this script can be found [here](https://git.psu.edu/yuj179/cg_simtk_protain_folding/-/tree/master/example/parse_cg_cacb_prm).

#### 2. Syntax
```bash
parse_cg_cacb_prm.py
  --prmfile | -p <CG.prm> Charmm prm file for CG model
  --topfile | -t <CG.top> Charmm top file for CG model
```
#### 3. Notes
- If your .prm file is a combined parameter file for multiple topologies, every topology file need to be specified after -t.
<br> E.g., `-t "AAA.top BBB.top CCC.top"`
