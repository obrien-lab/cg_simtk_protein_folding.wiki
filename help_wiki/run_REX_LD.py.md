**Table of contents**

[[_TOC_]]

#### 1. Introduction
This script runs a Langevin dynamics (LD) simulation for the CG protein model. This simulation is parallelized using multiple CPU processors.

| Required Module | Required Script | Required Software |
| ------ | ------ | ------ |
| [`openmm`](http://openmm.org/)<br>[`parmed`](http://parmed.github.io/ParmEd/html/index.html) | None | None |

Source code can be found [here](https://git.psu.edu/yuj179/cg_simtk_protain_folding/-/blob/master/CG_protein_parameterization/run_REX_LD.py).

#### 2. Syntax
```bash
run_REX_LD.py
  --psffile | -p <CG.psf> Charmm psf file
  --corfile | -c <CG.cor> Charmm cor file
  --prmfile | -x <CG.xml> OpenMM xml forcefield file
  --temperature | -t <xxx Kelvin> Simulation temperature in Kelvin
  --strtemp | -b <xxx Kelvin> Start temperature to generate velocity
  --totalstep | -s <xxx Steps> Total simulation steps
  --processnum | -n <xxx Processors> Processor number for this run in parallel
  --outname | -o <xxx.dcd> Trajectory file name
  [--help | -h] Print this information
```

#### 3. Example
- To run LD simulations for CAT-III at 310K for 10000 steps using 4 CPU processors
```
run_REX_LD.py -p 3cla_m_clean_cg.psf -c 3cla_m_clean_cg.cor -x 3cla_m_clean_nscal1_fnn1_go_bt.xml -t 310 -b 310 -s 10000 -n 4 -o test
```
This will create a dcd file `test.dcd` and a progress report in stdout.
