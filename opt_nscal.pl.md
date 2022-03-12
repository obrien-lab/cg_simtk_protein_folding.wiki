**Table of contents**

[[_TOC_]]

#### 1. Introduction
An automated script to find the optimized *n*<sub>scale</sub> for each domain/interface according to [5 levels of *n*<sub>scale</sub> values](#4-basic-theory) by using OpenMM.

| Required Module | Required Script | Required Software |
| ------ | ------ | ------ |
| None | [`create_cg_protein_model.py`](create_cg_protein_model.py)<br>[`parse_cg_prm.py`](parse_cg_prm.py)<br>[`calc_native_contact_fraction.pl`](calc_native_contact_fraction.pl) | [`Stride`](http://webclu.bio.wzw.tum.de/stride/) |

Source code can be found [here](https://git.psu.edu/yuj179/cg_simtk_protain_folding/-/blob/master/CG_protein_parameterization/opt_nscal.pl). A demo of this script can be found [here](https://git.psu.edu/yuj179/cg_simtk_protain_folding/-/tree/master/example/opt_nscal).

#### 2. Syntax
```bash
opt_nscal.pl
  --input | -i <INPUT.PDB> for CG model creation
  --domain | -d <DOMAIN.DAT> for domain defination
  --ppn | -n <number of CPUs> for each trajectory
  [--restart | -r] <0 or 1> restart optimization. Default 0, not restart. 
  [--help | -h]
```

#### 3. Example of DOMAIN.DAT
```bash
1:96 302:350 a #Domain 1 is from resid 1 to 96 and 302 to 350, and in alpha-helix class
97:155 b #Domain 2 is from resid 97 to 155 and in beta-sheet class
156:301 c #Domain 3 is from resid 156 to 301 and in alpha-beta class
```

Structural class could only be one of a: alpha-helix, b: beta-sheet or c: alpha/beta.

#### 4. Basic theory
An arbitrary protein can be parameterized using the following strategy: The protein is coarse-grained using our [CG force field](). The native vdW interactions are divided into groups based on the domains defined by [CATH database](https://www.cathdb.info/); *n*<sub>scale</sub> is assigned as the first-level value according to the domain’s structural class (or interface). We then perform 10 parallel 1-μs MD simulations at 310 K for this CG model and monitor the *Q* value (fraction of native contacts formed) of each domain and interface. The domain or interface is regarded stabilized when all the 10 trajectories have the *Q* values greater than the threshold \<*Q*<sub>kin</sub>\> = 0.6688 for no less than 98% of the simulation time. We then increase the *n*<sub>scale</sub> values of the destabilized domains and interfaces to the next level and keep the other’s *n*<sub>scale</sub> values invariant and generate the next CG model, until all the domains and interfaces are stabilized. If a domain or interface cannot be stabilized even using the highest level of *n*<sub>scale</sub>, the median *n*<sub>scale</sub> value (i.e., level 3) of the corresponding structural class will be used to generate the final CG model regardless of the stability.

**Table 1**. *n*<sub>scale</sub> levels used to parameterize an arbitrary protein

| Structural Class | Level 1 | Level 2 | Level 3 | Level 4 | Level 5 |
| ------ | ------ | ------ | ------ | ------ | ------ |
| &alpha; | 1.1954 | 1.4704 | 1.7453 | 2.0322 | 2.5044 |
| &beta; | 1.4732 | 1.8120 | 2.1508 | 2.5044 | 2.5044 |
| &alpha;/&beta; | 1.1556 | 1.4213 | 1.6871 | 1.9644 | 2.5044 |
| Interface | 1.2747 | 1.5679 | 1.8611 | 2.1670 | 2.5044 |
