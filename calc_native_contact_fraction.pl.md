#### 1. Introduction
This script calculates Q vs. time for a given post-translational folding trajectory.

| Required Module | Required Script | Required Software |
| ------ | ------ | ------ |
| None | None | None |

Source code can be found [here](../blob/master/Analysis_protocol/calc_native_contact_fraction.pl). A demo of this script can be found [here](../tree/master/example/calc_native_contact_fraction).

:warning: This script was updated on December 29, 2025, to fix a bug that caused intra-domain interactions to be undercounted when a domain consists of discrete peptide segments. The original version is unaffected for domains composed of a single segment. We recommend using the updated version for Q calculations.

#### 2. Syntax
```bash
perl calc_native_contact_fraction.pl
  --input | -i <INPUT.COR> for identify native contacts
  --domain | -d <DOMAIN.DAT> for domain defination
  [--secs | -s] <SECONDARY STRUCTURE> for secondary 
                structure defination. If no file specified,
                it will calculate all native contacts regardless
                of the secondary structure.
  --traj | -t <TRAJ.DCD> for simulation trajectory
  [--begin | -b] <START STEP> to split trajectory. 
                 Default is 1
  [--end | -e] <END STEP> to split trajectory. 
               Default is the end frame.
  [--meaningful | -m] <1 or 0> 1 to only output the fraction of 
                      native contacts in the domains and interfaces 
                      that have native contacts;
                      0 to calculate all possible interfaces.
                      The domains and interfaces have no native contacts 
                      will always has Q = 1.
                      Default is 0. 
  [--mask | -k] <MASK> for a subset of residues to calculate their
                native contacts with all other residues. 
                Default is 'all'.
                Example MASK: 
                '1-45' for selection from resid 1 to 45;
                '1,3,5-9' for selection of resid 1, 3 
                and from 5 to 9.
  [--outdir | -o] <DIRECTORY> for the outputs. Default is the directory
                  of your trajectories
  [--restart | -r] <0 or 1> 0: Do not restart calculation; 1: Restart 
                            calculation. Default is 0.
  [--help | -h]
```

#### 3. Examples
- Example `<SECONDARY STRUCTURE>` file for CAT III
```
1 13 23
2 27 35
3 36 45
4 50 63
5 70 73
6 76 80
7 84 91
8 96 101
9 108 122
10 138 143
11 166 169
12 178 188
13 194 209
```
The format at each line is "index start_residue_number end_residue_number". The residue number starts from 1. Each line gives the start and end of one secondary structure element.

- Example `<DOMAIN.DAT>` file for DDLB (4c5c, three domains)
```
1:84 c
85:110 184:306 c
111:183 c
```

#### 4. Basic theory
The fraction of native contacts (Q) for a given structure is calculated as

<img src="https://latex.codecogs.com/svg.image?\inline&space;Q&space;=&space;\frac{{\sum}_{i&space;\in&space;I}&space;{\sum}_{j&space;\in&space;J}&space;\Theta&space;(i,&space;j&space;|&space;\text{Current})}{{\sum}_{i&space;\in&space;I}&space;{\sum}_{j&space;\in&space;J}&space;\Theta&space;(i,&space;j&space;|&space;\text{Native})}&space;&space;" title="equation" /> &nbsp;&nbsp;&nbsp;(Eq. 1)

where ![equation](https://latex.codecogs.com/svg.image?\inline&space;I) is the set of residues that satisfy `<SECONDARY STRUCTURE>`, `<DOMAIN.DAT>` and `<MASK>`; ![equation](https://latex.codecogs.com/svg.image?\inline&space;J) is the set of residues that satisfy `<SECONDARY STRUCTURE>` and `<DOMAIN.DAT>`. ![equation](https://latex.codecogs.com/svg.image?\inline&space;\Theta&space;(i,&space;j&space;|&space;\text{Current})) and ![equation](https://latex.codecogs.com/svg.image?\inline&space;\Theta&space;(i,&space;j&space;|&space;\text{Native})) are the step functions that equal 1 when residue i and j have native contact and equal 0 when i and j don't have native contact in the current structure and native structure, respectively. The native contacts are identified as the residue i and j (j > i+3) where the distance between the C&alpha; atoms does not exceed 1.2 times the native distance and the native distance does not exceed 8 &#8491;.


