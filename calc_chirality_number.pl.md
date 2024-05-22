#### 1. Introduction
This script is used to calculate ![equation](https://latex.codecogs.com/svg.image?\inline&space;K) vs. time for a given C-alpha protein structure/trajectory, where ![equation](https://latex.codecogs.com/svg.image?\inline&space;K) is the fraction of chirality states that are identical to those in the native structure. It can be used to identify 'mirror-image' conformations, which are considered as artifacts due to the simplified CG force field.
<br> :warning: Only C-alpha trajectory and structure are accepted. If user wants to calculate K metric for an all-atom simulation, extract the C-alpha trajectory (.dcd file) using, for example, [mdtraj](http://mdtraj.org/); and the C-alpha native structure (.cor file) using [parmed](https://parmed.github.io/ParmEd/html/index.html)

| Required Module | Required Script | Required Software |
| ------ | ------ | ------ |
| None | None | None |

Source code can be found [here](../blob/master/Analysis_protocol/calc_chirality_number.pl).

#### 2. Syntax
```bash
perl calc_chirality_number.pl
  --input | -i <INPUT.COR> for identify native contacts
  --domain | -d <DOMAIN.DAT> for domain defination
  --secs | -s <SECONDARY STRUCTURE> for secondary 
              structure defination. 
  --traj | -t <TRAJ.DCD> for simulation trajectory
  [--begin | -b] <START STEP> to split trajectory. 
                 Default is 1
  [--end | -e] <END STEP> to split trajectory. 
               Default is the end frame.
  [--outdir | -o] <DIRECTORY> for the outputs. Default is the directory
                  of your trajectories
  [--restart | -r] <0 or 1> 0: Do not restart calculation; 1: Restart 
                            calculation. Default is 0.
  [--help | -h]

```
#### 3. Example
- To calculate ![equation](https://latex.codecogs.com/svg.image?\inline&space;K) vs. t from an entire trajectory of ecPGK and direct the output to `./analysis/chirality/`:
```
calc_chirality_number.pl -i ./setup/1zmr_model_clean_ca.cor -d ./setup/domain_def.dat -s ./setup/secondary_struc_defs.txt -t ./prod_traj_reduce_saving/1_prod.dcd -o ./analysis/chirality/
```
- The input domain defination `./setup/domain_def.dat` looks like
```
1:164 374:387 c
165:373 c
```
- The input secondary structure defination `./setup/secondary_struc_defs.dat` looks like
```
1 15 19
2 34 50
3 53 57
4 74 84
5 89 92
6 106 109
7 123 132
8 135 138
9 153 156
10 160 163
11 165 178
12 185 190
13 198 206
14 210 214
15 215 225
16 238 247
17 256 260
18 269 273
19 282 286
20 288 300
21 303 307
22 319 331
23 335 339
24 341 350
25 364 371
26 376 385
```
- The output file is `./analysis/K_1_prod.dat` and looks like
```
       D_1        D_2        1|2      total
    0.5263     0.5185     0.5306     0.5102 
    0.5789     0.4074     0.4898     0.4694 
    0.5263     0.4444     0.4694     0.5102 
    0.5263     0.6296     0.5714     0.5918 
    0.4737     0.5556     0.4898     0.4694 
    0.3684     0.4815     0.4286     0.4286 
    0.5263     0.4444     0.4490     0.4694 
    0.5263     0.4074     0.4694     0.4490 
```

#### 4. Basic theory
The 'mirror image' conformations involve reversing the chirality of secondary structure packing against the native structure (Fig. 1). 

<img src="uploads/img/mirror_image_conformation.jpg" width="350">

**Figure 1**. Illustration of the ‘mirror-image’ conformations. (a) Quantification of the changes in secondary structure packing chirality. As an example, a small protein that contains three alpha-helices is presented in the native (left) and ‘mirror-image’ (right) conformations. The protein chain is color-coded from N-ter (red) to C-ter (blue). The five vectors defined by the six C-alpha atoms at the start and end of the three alpha-helices are marked as black arrows. Chirality values of the three adjacent vectors (Eq. 1) and the K value (Eq. 2) of the mirror image are shown at the bottom. Here K = 0 because none of the chirality values is identical to the native conformation. (b) An example ‘mirror-image’ conformation found in the N-ter domain of our simulated ecPGK. The domain is color-coded from N-ter (red) to C-ter (green). The Q and K values are provided at the bottom, where K = 0.21, indicating significant chirality change in the secondary structure packing.

Chirality is assessed using the modified equation based on the one proposed by Kwiecińska & Cieplak [[1]](#1):

<img src="https://latex.codecogs.com/svg.image?C_i=\mathrm{sgn}\left[\frac{(\boldsymbol{v}_i\times\boldsymbol{v}_{i&plus;1})\cdot\boldsymbol{v}_{i&plus;2}}{|\boldsymbol{v}_i|\cdot|\boldsymbol{v}_{i&plus;1}\cdot|\boldsymbol{v}_{i&plus;2}|}\right]" title="equation" /> &nbsp;&nbsp;&nbsp;(Eq. 1)

where ![equation](https://latex.codecogs.com/svg.image?\inline&space;\boldsymbol{v}_i=\boldsymbol{r}_{i&plus;1}-\boldsymbol{r}_{i}), ![equation](https://latex.codecogs.com/svg.image?\inline&space;\boldsymbol{r}_{i}) is the coordinates of the i-th C-alpha atom at the start or end of a secondary structure element identified in the crystal structure, and ‘sgn’ is the sign function that returns the sign of a real number. Secondary structure elements are identified for alpha-helices and beta-sheets using [Stride](http://webclu.bio.wzw.tum.de/stride/). The coordinates of start and end C-alpha atoms are pooled into a ![equation](https://latex.codecogs.com/svg.image?\inline&space;N\times3) array for all secondary structure elements and ![equation](https://latex.codecogs.com/svg.image?\inline&space;C_{i}) is computed using four adjacent coordinates, resulting ![equation](https://latex.codecogs.com/svg.image?\inline&space;N-3) values. We characterized the chirality for both native (![equation](https://latex.codecogs.com/svg.image?\inline&space;C_{i}^{N})) and simulated (![equation](https://latex.codecogs.com/svg.image?\inline&space;C_{i}^{Sim})) structures. The changes in chirality are then characterized using the order parameter K: 

<img src="https://latex.codecogs.com/svg.image?K=\frac{1}{N-3}\sum_{i}^{N-3}\Theta\left(C_{i}^{N}\cdot&space;C_{i}^{Sim}\geq&space;0\right)" title="equation" /> &nbsp;&nbsp;&nbsp;(Eq. 2)

where ![equation](https://latex.codecogs.com/svg.image?\inline&space;\Theta) is a step function that equals 1 when the condition is satisfied and 0 otherwise. K equals 1 when the chirality of secondary structure packing is identical to the native structure, while close to 0 indicating reversed chirality. Note that K can be very small in an unfolded structure and therefore should be considered together with the order parameter Q. 

#### 5. Reference

<a id="1">[1]</a>: Kwiecińska, J. I., & Cieplak, M. (2005). Chirality and protein folding. Journal of Physics: Condensed Matter, 17(18), S1565. https://doi.org/10.1088/0953-8984/17/18/013


