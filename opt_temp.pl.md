**Table of contents**

[[_TOC_]]

#### 1. Introduction
This script optimize the temperature windows for pt-REMD simulation to ensure the good sampling quality around the melting temperature of the given protein. 

| Required Module | Required Script | Required Software |
| ------ | ------ | ------ |
| None | [`analysis_folding_stability.pl`](./analysis_folding_stability.pl)<br>[`parallel_temperature_REX.py`](./parallel_temperature_REX.py) | None |

Source code can be found [here](https://git.psu.edu/yuj179/cg_simtk_protain_folding/-/blob/master/CG_protein_parameterization/opt_temp.pl). 

#### 2. Syntax
- To optimize the temperature windows on local machine
```bash
opt_temp.pl
```
- To optimize the temperature windows on PSU ACI cluster (replace *X*s with the corresponding values)
```bash
qsub -N X -l nodes=X:ppn=X -l mem=X -l walltime=X -f opt_temp.pl -A X
```

#### 3. Basic theory
To get a good sampling in pt-REMD simulations, the temperature distribution of windows need to be optimized so that the melting temperature *T<sub>m</sub>* needs to be located near the center of the temperature range and the exchange ratio of each window need to keep within 0.4 and 0.6 (not too low and not too high).

The entire procedure is summarized in Figure 1:

<img src="uploads/img/opt_temp_scheme.png" width="500">

**Figure 1**. Scheme diagram of the temperature windows optimization procedure
