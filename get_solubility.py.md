#### 1. Introduction
This script estimates the aggregation, degradation and Hsp70 binding propensities for the post-translational metastable states and estimates the percent of soluble protein in each metastable state.
- This script will generate a data file `solubility.dat` that contains the columns `State`: metastable state id; `Agg_SA_avg`: average solvent accessible surface area (SASA) of the aggregation-prone region; `Agg_SA_std`: standard deviation of the SASA of the aggregation-prone region; `Deg_SA_avg`: average SASA of the degradation-prone region; `Deg_SA_std`: standard deviation of the SASA of the degradation-prone region; `CB_SA_avg`: average SASA of the Hsp70 binding region; `CB_SA_std`: standard deviation of the SASA of the Hsp70 binding region; `Agg_Prop`: aggregation propensity; `Agg_95CI`: 95%CI of the aggregation propensity; `Deg_Prop`: degradation propensity; `Deg_95CI`: 95%CI of the degradation propensity; `CB_Prop`: Hsp70 binding propensity; `CB_95CI`: 95%CI of the Hsp70 binding propensity; `Tot_Prop`: total solubility propensity; `Sol_Perc`: percent of soluble protein and `Sol_95CI`: 95%CI of the percent of soluble protein. 

:warning: Must have a data file of [AmylPred2](http://aias.biol.uoa.gr/AMYLPRED2/) results for the aggregation-prone region, a fasta sequence file of the protein and a fully-disordered protein structure in a pdb file prepared before use.

| Required Module | Required Script | Required Software |
| ------ | ------ | ------ |
| [`mdtraj`](http://mdtraj.org/)<br>[`parmed`](http://parmed.github.io/ParmEd/html/index.html) | [`backmap.py`](./backmap.py) | [`ChaperISM`](https://github.com/BioinfLab/ChaperISM) |

Source code can be found [here](https://git.psu.edu/yuj179/cg_simtk_protain_folding/-/blob/master/Analysis_protocol/get_solubility.py). A demo of this script can be found [here](https://git.psu.edu/yuj179/cg_simtk_protain_folding/-/tree/master/example/get_solubility).

#### 2. Syntax
```bash
get_solubility.py
  --ctrlfile | -f <sol.ctrl> Control file for solubility estimation.
  [--help | -h] Print help information
```
#### 3. Parameters in Control file
| Keywords | Type | Intepretation |
| ------ | ------ | ------ |
| traj_file | string | Path to the `.dcd` file of sampled post-translational representative structures. |
| psf_file | string | Path to the `.psf` file of the CG protein. |
| native_AA_pdb | string | Path to the all-atom native pdb file of the CG protein for backmapping. |
| num_samples | int | Number of the sampled representative structures in each metastable state. Default is 5. |
| n_boot | int | Number of bootstrapping resampling to run for the 95%CI estimation. Default is 10000. |
| fasta_seq | string | Path to the text file of fasta sequence. |
| disordered_pdb | string | Path to the `.pdb` file of the fully disordered protein structure. |
| offset_sel | string | Amber-style mask string for the selection of the region that will not be taken into account in estimating the solubility. Default is nothing selected. |
| agg_prop_file | string | Path to the data file of AmylPred2 results for the aggregation-prone region. |
| deg_sel | string | Amber-style mask string for the selection of the degradation-prone region. Default is all of the hydrophobic residues, i.e., ":ILE,VAL,LEU,PHE,CYS,MET,ALA,GLY,TRP". |

#### 4. Example of Control file
```
traj_file = /storage/home/yuj179/mygroup/screening_2nd/4kjk/analysis/MSM/act_combine/sampled_traj.dcd
psf_file = /storage/home/yuj179/mygroup/screening_2nd/4kjk/post_translation/fast/1-50/setup/4kjk_model_clean_ca.psf
native_AA_pdb = /storage/home/yuj179/mygroup/screening/gen_parameter/4kjk/4kjk_model_clean.pdb
num_samples = 5
n_boot = 10000
fasta_seq = 4kjk_fasta.txt
disordered_pdb = ./seq_min.pdb
agg_prop_file = ./agg_pro.dat
deg_sel = :ILE,VAL,LEU,PHE,CYS,MET,ALA,GLY,TRP
```

#### 5. Basic theory
The percent soluble protein ![equation](https://latex.codecogs.com/svg.image?\inline&space;f_i^{\mathrm{sol}}) was estimated using the following equation:

<img src="https://latex.codecogs.com/svg.image?\inline&space;f_i^{\mathrm{sol}}&space;=&space;\frac{\chi_{\mathrm{disordered}}^{\mathrm{insol}}&space;-&space;\chi_i^{\mathrm{insol}}}{\chi_{\mathrm{disordered}}^{\mathrm{insol}}&space;-&space;\min&space;(\chi_i^{\mathrm{insol}})}&space;\times&space;100&space;\%&space;&space;" title="equation" /> (1)

where ![equation](https://latex.codecogs.com/svg.image?\inline&space;\chi_i^{\mathrm{insol}}), ![equation](https://latex.codecogs.com/svg.image?\inline&space;\chi_{\mathrm{disordered}}^{\mathrm{insol}}) and ![equation](https://latex.codecogs.com/svg.image?\inline&space;\min&space;(\chi_i^{\mathrm{insol}})) are the insolubility propensities of state ![equation](https://latex.codecogs.com/svg.image?\inline&space;i), the fully disordered structure and the minimum propensity value throughout all states, respectively. The fully disordered protein has no secondary and tertiary structure elements and was built as a linear sequence of amino acid residues. The insolubility propensity ![equation](https://latex.codecogs.com/svg.image?\inline&space;\chi^{\mathrm{insol}}) was estimated by taking into account of the aggregation propensity ![equation](https://latex.codecogs.com/svg.image?\inline&space;\chi^{\mathrm{agg}}), degradation propensity ![equation](https://latex.codecogs.com/svg.image?\inline&space;\chi^{\mathrm{deg}}) and subtracting the Hsp70 binding propensity ![equation](https://latex.codecogs.com/svg.image?\inline&space;\chi^{\mathrm{Hsp70}}) that is considered to prevent the misfolding protein from aggregation:

<img src="https://latex.codecogs.com/svg.image?\inline&space;\chi^{\mathrm{insol}}&space;=&space;\chi^{\mathrm{agg}}&space;+&space;\chi^{\mathrm{deg}}&space;-&space;\chi^{\mathrm{Hsp70}}&space;&space;" title="equation" /> (2)

For a given metastable state, the aggregation, degradation and Hsp70 binding propensities were evaluated as the relative change of the mean solvent accessible surface area (SASA) of the aggregation-prone, degradation-prone and Hsp70 binding regions of the representative protein structures (or the modeled fully disordered structure) against the mean SASA of the native state, respectively:

<img src="https://latex.codecogs.com/svg.image?\inline&space;\chi&space;=&space;\frac{\langle&space;SASA&space;\rangle}{\langle&space;SASA_{\mathrm{native}}&space;\rangle}&space;-&space;1&space;&space;" title="equation" /> (3)

A negative ![equation](https://latex.codecogs.com/svg.image?\inline&space;\chi) value indicates a lower propensity than the native state. The aggregation-prone region was predicted by the [AmylPred2 server](http://aias.biol.uoa.gr/AMYLPRED2/)[[1]](#1). The degradation-prone region was simply set as the hydrophobic residues (Ile, Val, Leu, Phe, Cys, Met, Ala, Gly and Trp). The Hsp70 binding region was predicted by using [ChaperISM](https://github.com/BioinfLab/ChaperISM)[[2]](#2). Note that, in some cases, for example CAT-III, the trimerization interface area (residue 25 to 33 and 150 to 157) was subtracted from the above SASAs. The 95% CIs of the propensities and the percent soluble protein were estimated using bootstrapping method (resample 10,000 times).

#### 6. References

<a id="1">[1]</a>: Tsolis, A. C., Papandreou, N. C., Iconomidou, V. A., & Hamodrakas, S. J. (2013). A consensus method for the prediction of ‘aggregation-prone’peptides in globular proteins. PloS one, 8(1), e54175. https://doi.org/10.1371/journal.pone.0054175

<a id="2">[2]</a>: Gutierres, M. B. B., Bonorino, C. B. C., & Rigo, M. M. (2020). ChaperISM: improved chaperone binding prediction using position-independent scoring matrices. Bioinformatics, 36(3), 735-741. https://doi.org/10.1093/bioinformatics/btz670


