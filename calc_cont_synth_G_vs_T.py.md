**Table of contents**

[[_TOC_]]

#### 1. Introduction
This script is used to calculate G vs. time for CSP trajectoris.

| Required Module | Required Script | Required Software |
| ------ | ------ | ------ |
| [`mdtraj`](http://mdtraj.org/)<br>[`parmed`](http://parmed.github.io/ParmEd/html/index.html) | [`calc_entanglement_number.pl`](./calc_entanglement_number.pl) | None |

Source code can be found [here](https://git.psu.edu/yuj179/cg_simtk_protain_folding/-/blob/master/Analysis_protocol/calc_cont_synth_G_vs_T.py). 

#### 2. Syntax
```bash
python calc_cont_synth_G_vs_T.py 
  <eject_offset> Number of amino acid residues that will be considered as inside the exit tunnel 
                 and will not claculate G values (In another word, only the part of nascent chain 
                 that has already emerged outside ribosome will be used to calculate G). If 0, all 
                 the nascent chain length will be used to calculate G.
  <num_proc> Number of processors you want to use to parallelize this calculation.
  [<work_folder_list>] List of working folders. If not specified, the current directory will be used.
                       The working folders must have the default file structure after running CSP (have 
                       info.log, setup/, output/ and traj/).
```

#### 3. Examples
- To calculate G vs. time for the CSP trajectories in `./` at full nascent chain lengths using 20 CPU processors:
```
calc_cont_synth_G_vs_T.py 0 20
```
This will yeilds the output files `G_full_vs_T/G_*_t.dat`, where * is the trajectory id.

- To calculate G vs. time for the CSP trajectories in `./` at ejected part of the nascent chain (30 AA offset) using 20 CPU processors:
```
calc_cont_synth_G_vs_T.py 30 20
```
This will yeilds the output files `G_eject_vs_T/G_*_e.dat`, where * is the trajectory id.

- An example output file:
```
    Time (s)   Len Stage  max_g     G1     G2     G3     G4     G5  fGtot 
    0.000325     1     1    0,0      0      0      0      0      0 0.0000 
    0.000650     1     1    0,0      0      0      0      0      0 0.0000 
    0.000975     1     1    0,0      0      0      0      0      0 0.0000 
    0.001299     1     1    0,0      0      0      0      0      0 0.0000 
    0.001334     1     1    0,0      0      0      0      0      0 0.0000 
    0.001658     1     2    0,0      0      0      0      0      0 0.0000 
```
`Stage` can be 1: A-site aa-tRNA inserted; 2: peptide bond formed, 3: A-site nc-tRNA translocated to P-site. `Len` is the nascent chain length. `max_g`, `G1` to `G5` and `fGtot` can be found in [here](./calc_entanglement_number.pl).