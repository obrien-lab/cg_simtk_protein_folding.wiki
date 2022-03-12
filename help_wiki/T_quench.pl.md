**Table of contents**

[[_TOC_]]

#### 1. Introduction
This is an automated script to build CG model from a pdb file and then run temperature quenching simulations.
This will automatically submit a job on PSU ACI cluster for a given number of trajectories to run. The simulation will be terminated when the fraction of native contacts formed in the structure is higer than a given threshold by `-q` for consecutive 150 ps.
<br>:warning: This script is designed to submit jobs on PSU ACI clusters, not compatible to other computational clusters.

| Required Module | Required Script | Required Software |
| ------ | ------ | ------ |
| None | [`create_cg_protein_model.py`](create_cg_protein_model.py)<br>[`temperature_quenching.py`](temperature_quenching.py) | [`Stride`](http://webclu.bio.wzw.tum.de/stride/) |

Source code can be found [here](https://git.psu.edu/yuj179/cg_simtk_protain_folding/-/blob/master/CG_protein_parameterization/T_quench.pl). 

#### 2. Syntax
```bash
T_quench_nbx_3.pl
  --input | -i <INPUT.PDB> for CG model creation
  --model | -m <ca or cacb> ca for CA cg model;
               cacb for CA-CB cg model
  --nscal | -n <NUM> for nscal
  --ntraj | -t <NUM> for number of trajectories
  --qthreshold | -q <NUM> for determining folded state
  [--totalprocnum | -p] <NUM> for total cpu number required.
  [--allocation | -a] <"ACCOUNT"> for ACI cluster. 
  [--walltime | -w] <"TIME"> for ACI cluster. 
                    Default is "10:00:00:00"
  [--help | -h]
```
