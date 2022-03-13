#### 1. Introduction
This script estimates the protein folding stability at a given temperature from pt-REMD data using WHAM. <br>
:warning: This script need to be run in the working directory of your pt-REMD simulation.

| Required Module | Required Script | Required Software |
| ------ | ------ | ------ |
| None | `wham_general_v1.29.pl`<br>`dGns.pl`<br>[`calc_native_contact_fraction.pl`](calc_native_contact_fraction.pl)<br>[`get_Ep_from_dcd.py`](get_Ep_from_dcd.py) | [`pywham`](http://pywham.net/) |

Source code can be found [here](https://git.psu.edu/yuj179/cg_simtk_protain_folding/-/blob/master/CG_protein_parameterization/analysis_folding_stability.pl). A demo of this script can be found [here](https://git.psu.edu/yuj179/cg_simtk_protain_folding/-/tree/master/example/analysis_folding_stability).

:warning: Contact [O'Brien lab](https://obrien.vmhost.psu.edu/) to obtain the script `wham_general_v1.29.pl`. Alternatively, set `-e pywham.py` to use pywham.

#### 2. Syntax
```bash
analysis_folding_stability.pl 
  --input | -i <INPUT.log> from REX simulation
  --model | -m <ca or cacb> ca for CA cg model; cacb for CA-CB cg model
  --temperature | -t <TEMPERATURE> for stability calculation;
                     0 means skip stability calculation and only
                     calculate Cv (heat capacity).
  [--exec | -e <EXECUTABLE>] for running wham. 
                             Can be 'wham_general_v1.29.pl', 'pywham.py' or 'mix'.
                             'mix' will use 'pywham.py' to do the initial free energy 
                             estimation and use 'wham_general_v1.29.pl' to further 
                             estimate the probability distribution on the orderparameter Q.
                             Default is 'wham_general_v1.29.pl'.
  [--start | -s] <STEP> start for trajectories selection. Default is 1.
  [--help | -h]
```

#### 3. Basic theory
To estimate the protein folding stability, we use WHAM[[1]](#1) to estimate the heat capacity *C*<sub>v</sub> and the probality of protein folding *P*<sub>N</sub>. The melting temperature *T*<sub>m</sub> is identified as the temperature where the *C*<sub>v</sub> of the particular protein reaches its maxima. We use the fraction of native contact *Q* as the order parameter and the threshold *Q*<sub>eq</sub> used to identify the folded and unfolded states is chosen as the *Q* value where the cumulative probability reaches 0.5 at *T*<sub>m</sub>. The folded states are then identified as *Q* > *Q*<sub>eq</sub>. The protein stability ![equation](https://latex.codecogs.com/svg.image?\inline&space;\Delta&space;G_{\text{UN}}^{\text{sim}}) at the temperature ![equation](https://latex.codecogs.com/svg.image?\inline&space;T) is then estimated by 

<img src="https://latex.codecogs.com/svg.image?\inline&space;\Delta&space;G_{\text{UN}}^{\text{sim}}&space;(T)=-k_{\text{B}}&space;T&space;\cdot&space;\mathrm{ln}[\frac{P_{\text{N}}&space;(T)}{(1-P_{\text{N}}&space;(T)}]&space;&space;" title="equation" /> (1)

where ![equation](https://latex.codecogs.com/svg.image?\inline&space;k_{\text{B}}) is the Boltzmann constant.

#### 4. References

<a id="1">[1]</a>: Kumar, S., Rosenberg, J. M., Bouzida, D., Swendsen, R. H., & Kollman, P. A. (1992). The weighted histogram analysis method for free‐energy calculations on biomolecules. I. The method. Journal of computational chemistry, 13(8), 1011-1021. https://doi.org/10.1002/jcc.540130812


