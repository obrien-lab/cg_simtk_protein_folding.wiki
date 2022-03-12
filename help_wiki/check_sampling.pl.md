**Table of contents**

[[_TOC_]]

#### 1. Introduction
This script checks the sampling quality for a pt-REMD simulation. It will generate the potential energy distribution for each window; the high to low exchange vs. step for each replica and the convergency of the heat capacity in analysis/sampling/. <br>
:warning: This script need to be run in the working directory of your pt-REMD simulation.

| Required Module | Required Script | Required Software |
| ------ | ------ | ------ |
| None | None | [`pywham`](http://pywham.net/)<br>[`matlab`](https://www.mathworks.com/products/matlab.html) |

Source code can be found [here](https://git.psu.edu/yuj179/cg_simtk_protain_folding/-/blob/master/CG_protein_parameterization/check_sampling.pl). 

#### 2. Syntax
```bash
check_sampling.pl 
  <log file> The path to the log file of the pt-REMD simulation;
  [<steps to skip>] Steps to skip when run pywham to get heat capacity. Default 0;
  [<type of outputs>] 0: Only the potential energy distribution plot will be generated;
                      1: All outputs will be generated;
                      2: The potential energy distribution plot and the high to low exchange plot will be generated;
                      3: The potential energy distribution plot and the convergency of the heat capacity plot will be generated;
                      Default 0.
```

#### 3. Basic theory
An insufficient sampling in pt-REMD simulations will cause problems in estimating the thermodynamic properties including the heat capacity, free energy profile and the protein folding stability. 

To check the sampling quality for a pt-REMD simulation, the potential energy distribution is the first factor to look at. A pt-REMD simulation with good sampling will give us a potential energy distribution like the left pannel in Fig. 1. You can find the distribution covers all the energy range. However, for an insufficient sampling, you will find a potential energy distribution has a gap within the energy range, like the right pannel Fig. 1. The gap is usually emerged at the phase transition region. 

<img src="uploads/img/1ryk_Ep_distribution_1.2.svg" width="350"> <img src="uploads/img/1poh_Ep_distribution_1.1.svg" width="350">

**Figure 1**. Potential energy distribution for the pt-REMD simulations of protein 1ryk with *n<sub>scale</sub>* = 1.2 (left) and protein 1poh with *n<sub>scale</sub>* = 1.1 (right).

Then, let's look at the high to low exchange vs. step plots for these two pt-REMD simulations in Fig. 2. The good sampling of pt-REMD for protein 1ryk (top pannel) has ~ 30 exchanges between the highest and lowest temperature windows for each replica, whereas the insufficient sampling of pt-REMD for protein 1poh (bottom pannel) has at most 1 exchange between the highest and lowest temperature windows for each replica.

<img src="uploads/img/1ryk_exchange_1.2.svg" width="800"><br><img src="uploads/img/1poh_exchange_1.1.svg" width="800">

**Figure 2**. Potential energy distribution for the pt-REMD simulations of protein 1ryk with *n<sub>scale</sub>* = 1.2 (top) and protein 1poh with *n<sub>scale</sub>* = 1.1 (bottom).

Finally, let's look at the convergency of heat capacity (Cv) in Fig. 3. Obviously, the heat capacity, as well as the melting temperature estimated from the heat capacity, is not converged for the insufficient sampling example (right pannel). 

<img src="uploads/img/1ryk_cv_sampling_1.2.svg" width="350"> <img src="uploads/img/1poh_cv_sampling_1.1.svg" width="350">

**Figure 3**. Convergency of heat capacity for the pt-REMD simulations of protein 1ryk with *n<sub>scale</sub>* = 1.2 (left) and protein 1poh with *n<sub>scale</sub>* = 1.1 (right).

All the factors together suggest that the sampling quality of protein 1poh with *n<sub>scale</sub>* = 1.1 is really bad and we need to run more steps or use other propocol to enhance sampling.
