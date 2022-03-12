**Table of contents**

[[_TOC_]]

#### 1. Introduction
This script is used to truncate the CG ribosome produced by [create_cg_ribosome_model.py](create_cg_ribosome_model.py) according to the centroid line of the exit tunnel. The tunnel is recommended to be detected by [MOLEOnline](https://mole.upol.cz/).

| Required Module | Required Script | Required Software |
| ------ | ------ | ------ |
| [`parmed`](http://parmed.github.io/ParmEd/html/index.html) | None | None |

Source code can be found [here](https://git.psu.edu/yuj179/cg_simtk_protain_folding/-/blob/master/CG_ribosome_parameterization/truncate_ribosome.py). A demo of this script can be found [here](https://git.psu.edu/yuj179/cg_simtk_protain_folding/-/tree/master/example/truncate_ribosome).

#### 2. Syntax
```bash
truncate_ribosome.py
  --psf | -p <ribosome.psf> input psf file
  --cor | -c <ribosome.cor> input cor file
  [--tunnel | -t] <tunnel_def.pdb> tunnel detected by MOLE (recommended)
                  If not defined, use x-axis as the tunnel central line.
  [--help | -h] Print help information
```
#### 3. Basic theory
The large subunit of the CG ribosome model is truncated by retaining the beads within 30 Å of the center line of the exit tunnel, the beads within 20 Å of the peptidyl transferase center (PTC, selected as A2602 in the 23S rRNA of the *E. coli* ribosome) and the beads of the ribosome surface near the tunnel exit, resulting 4,577 beads in the cropped CG *E. coli* ribosome.

<img src="uploads/img/cropped_ribo.png" width="350">

**Figure 1**. The truncated *E. coli* CG ribosome model
