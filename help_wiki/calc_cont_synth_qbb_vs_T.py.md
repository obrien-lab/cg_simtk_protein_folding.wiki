**Table of contents**

[[_TOC_]]

#### 1. Introduction
This script is used to calculate Q vs. time for CSP trajectoris.

| Required Module | Required Script | Required Software |
| ------ | ------ | ------ |
| [`mdtraj`](http://mdtraj.org/)<br>[`parmed`](http://parmed.github.io/ParmEd/html/index.html) | [`calc_native_contact_fraction.pl`](./calc_native_contact_fraction.pl) | None |

Source code can be found [here](https://git.psu.edu/yuj179/cg_simtk_protain_folding/-/blob/master/Analysis_protocol/calc_cont_synth_qbb_vs_T.py). 

#### 2. Syntax
```bash
python calc_cont_synth_qbb_vs_T.py 
  <domain_def> Domain definition file.
  <secondary_structure_def> Secondary structure definition file.
  <eject_offset> Number of amino acid residues that will be considered as inside the exit tunnel 
                 and will not claculate Q values (In another word, only the part of nascent chain 
                 that has already emerged outside ribosome will be used to calculate Q). If 0, all 
                 the nascent chain length will be used to calculate Q.
  <num_proc> Number of processors you want to use to parallelize this calculation.
  [<work_folder_list>] List of working folders. If not specified, the current directory will be used.
                       The working folders must have the default file structure after running CSP (have 
                       info.log, setup/, output/ and traj/).
  <if_normalize> 0 or 1. 0: not normalize the Q values (use the number of native contacts within the 
                 entire native structure); 1: normalize the Q values using the number of native 
                 contacts within the native structure at a certain nascent chain length (affected by 
                 <eject_offset>).
```

#### 3. Examples
- To calculate Q vs. time for the CSP trajectories in `./` at full nascent chain lengths and without normalization using 20 CPU processors:
```
calc_cont_synth_qbb_vs_T.py setup/domain_def.dat setup/secondary_struc_defs.txt 0 20 0
```
This will yeilds the output files `qbb_full_vs_T/qbb_raw_*_t.dat`, where * is the trajectory id.

- To calculate Q vs. time for the CSP trajectories in `./` at full nascent chain lengths and with normalization using 20 CPU processors:
```
calc_cont_synth_qbb_vs_T.py setup/domain_def.dat setup/secondary_struc_defs.txt 0 20 1
```
This will yeilds the output files `qbb_full_vs_T/qbb_norm_*_t.dat`, where * is the trajectory id.

- To calculate Q vs. time for the CSP trajectories in `./` at ejected part of the nascent chain (30 AA offset) and without normalization using 20 CPU processors:
```
calc_cont_synth_qbb_vs_T.py setup/domain_def.dat setup/secondary_struc_defs.txt 30 20 0
```
This will yeilds the output files `qbb_eject_vs_T/qbb_raw_*_e.dat`, where * is the trajectory id.

- To calculate Q vs. time for the CSP trajectories in `./` at ejected part of the nascent chain (30 AA offset) and with normalization using 20 CPU processors:
```
calc_cont_synth_qbb_vs_T.py setup/domain_def.dat setup/secondary_struc_defs.txt 30 20 1
```
This will yeilds the output files `qbb_eject_vs_T/qbb_norm_*_e.dat`, where * is the trajectory id.

- An example output file:
```
    Time (s)   Len Stage     D_1   total 
    0.000325     1     1  0.0000  0.0000 
    0.000650     1     1  0.0000  0.0000 
    0.000975     1     1  0.0000  0.0000 
    0.001299     1     1  0.0000  0.0000 
    0.001334     1     1  0.0000  0.0000 
    0.001658     1     2  0.0000  0.0000 
    0.001983     1     2  0.0000  0.0000 
    0.002308     1     2  0.0000  0.0000 
```
Stage can be 1: A-site aa-tRNA inserted; 2: peptide bond formed, 3: A-site nc-tRNA translocated to P-site. D_1 is the Q value of the first domain and total is the total Q value.