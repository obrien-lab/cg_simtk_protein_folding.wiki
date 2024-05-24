#### 1. Introduction
An updated version of [`opt_nscal.pl`](opt_nscal.pl), implemented with Python and can be run on both CPU and GPU platforms.

| Required Module | Required Script | Required Software |
| ------ | ------ | ------ |
| None | [`create_cg_protein_model.py`](create_cg_protein_model.py)<br>[`parse_cg_prm.py`](parse_cg_prm.py)<br>[`calc_native_contact_fraction.pl`](calc_native_contact_fraction.pl)<br>[`post_trans_single_run_v2.py`](post_trans_single_run_v2.py) | [`Stride`](http://webclu.bio.wzw.tum.de/stride/) |

Source code can be found [here](../blob/master/CG_protein_parameterization/opt_nscal.py).

#### 2. Syntax
```bash
opt_nscal.py
  --input | -i <input.pdb> for CG model creation
  --domain | -d <domain.dat> for domain defination
  [--temp | -t] <Temperature> in Kelvin
  [--ppn | -n] <number of CPUs> for each trajectory. Default 1.
          if 0, use a single GPU for each trajectory.
  [--tpn | -p] <total number of CPUs>. Default 10.
  [--ntraj | -j] <number of trajectories>. Default 10.
  [--restart | -r] <0 or 1> restart optimization. Default 0, not restart. 
  [--nscal | -s] <nscal_level.dat> for nscal levels. Default values were 
                 obtained from a training set of 18 small single-domain 
                 proteins.
  [--casm | -c] <0 or 1> CG model type. Default 0, C-alpha model.
                1, C-alpha side chain model.
  [--help | -h]
```

Examples and theory can be found [here](opt_nscal.pl).


