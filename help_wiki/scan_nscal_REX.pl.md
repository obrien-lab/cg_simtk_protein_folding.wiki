**Table of contents**

[[_TOC_]]

#### 1. Introduction
This is an automated script to scan the protein folding stability profile as changing *n*<sub>scale</sub> value. The protein folding stability profile will be used to find the optimized *n*<sub>scale</sub> value for CG model parameterization. <br>:warning: This script is designed to submit jobs on PSU ACI clusters, not compatible to other computational clusters. <br>:warning: User needs to copy [`opt_temp.pl`](opt_temp.pl) to the working directory if user wants to run temperature windows optimization.

| Required Module | Required Script | Required Software |
| ------ | ------ | ------ |
| None | [`create_cg_protein_model.py`](create_cg_protein_model.py)<br>[`opt_temp.pl`](opt_temp.pl)<br>[`parse_cg_prm.py`](parse_cg_prm.py)<br>[`run_REX_LD.py`](run_REX_LD.py)<br>[`parallel_temperature_REX.py`](parallel_temperature_REX.py)<br>[`analysis_folding_stability.pl`](analysis_folding_stability.pl) | [`Stride`](http://webclu.bio.wzw.tum.de/stride/) |

Source code can be found [here](https://git.psu.edu/yuj179/cg_simtk_protain_folding/-/blob/master/CG_protein_parameterization/scan_nscal_REX.pl). 

#### 2. Syntax
```bash
perl scan_nscal_REX.pl
  --input | -i <INPUT.PDB> for CG model creation
  --model | -m <ca or cacb> ca for CA cg model;
               cacb for CA-CB cg model.
  --nscalset | -n <"NUM1 NUM2 ..."> for nscal scan
  --tempset | -t <"NUM1 NUM2 ..."> for temperature windows
  [--opttemp | -o] <1 or 0> for temperature optimization starting 
                   from native state.
                   Default is 0: not optimize temperature distribution.
                   Cannot be used in restart calculation.
  [--unfolded | -u] <1 or 0> for REX starting from unfolded state.
                    Default is 0: starts from native state.
  [--restart | -r] <RESTART_STEPS> for restart. Must be an integer.
                   Must specify -n. Default is not restart.
  [--analysis | -x] <TARGET_T> for analysis. Defalt is 0, not run analysis.
  [--allocation | -a] <"ACCOUNT"> for ACI cluster. 
  [--walltime | -w] <"TIME"> for ACI cluster. 
                    Default is "10:00:00:00"
  [--help | -h]
```
#### 3. Examples of different jobs
- Temperature windows optimization
```bash
perl scan_nscal_REX.pl -i ***.pdb -m ca -n "1.2 1.3 1.4" -o 1 -a "open" -w "2:00:00:00"
```
- Run *n*<sub>scale</sub> scanning
```bash
perl scan_nscal_REX.pl -i ***.pdb -m ca -n "1.2 1.3 1.4" -t "290 300 310 320 330 340 350 360" -a "open" -w "2:00:00:00"
```
- Restart *n*<sub>scale</sub> scanning at step 12001
```bash
perl scan_nscal_REX.pl -m ca -n "1.2" -r 12001 -a "open" -w "2:00:00:00"
```
- Analysis at 298K
```bash
perl scan_nscal_REX.pl -m ca -n "1.2 1.3 1.4" -x 298 -a "open" -w "2:00:00:00"
```
