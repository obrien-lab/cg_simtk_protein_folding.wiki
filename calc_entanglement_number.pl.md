#### 1. Introduction
This script is used to calculate ![equation](https://latex.codecogs.com/svg.image?\inline&space;G) vs. time for a given C-alpha protein structure/trajectory, where ![equation](https://latex.codecogs.com/svg.image?\inline&space;G) is the fraction of native contacts that has a changed entanglement status compared with the native structure.
<br> :warning: Only C-alpha trajectory and structure are accepted. If user wants to calculate G metric for an all-atom simulation, extract the C-alpha trajectory (.dcd file) using, for example, [mdtraj](http://mdtraj.org/); and the C-alpha native structure (.cor file) using [create_cg_protein_model.py](create_cg_protein_model.py)

| Required Module | Required Script | Required Software |
| ------ | ------ | ------ |
| None | None | None |

Source code can be found [here](https://git.psu.edu/yuj179/cg_simtk_protain_folding/-/blob/master/Analysis_protocol/calc_entanglement_number.pl). A demo of this script can be found [here](https://git.psu.edu/yuj179/cg_simtk_protain_folding/-/tree/master/example/calc_entanglement_number).

:point_right: Some examples of misfolding protein structures with entanglements (noncovalent lassos) can be found [here](https://yuj179.github.io/topo_entanglements/).

#### 2. Syntax
```bash
perl calc_entanglement_number.pl
  --input | -i <INPUT.COR> for identify native contacts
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
- To calculate ![equation](https://latex.codecogs.com/svg.image?\inline&space;G) vs. t from an entire trajectory of Luciferase and direct the output to `./analysis/`:
```
calc_entanglement_number.pl -i 4g36_model_clean.cor -t traj_1_1.dcd -o ./analysis/
```
- The output file is `./analysis/G_traj_1_1.dat` and looks like
```
# G1: Gain entanglement and not switch chirality (e.g. 0 to 1)
# G2: Gain entanglement and switch chirality (e.g. -1 to 2)
# G3: Lose entanglement and not switch chirality (e.g. -2 to -1)
# G4: Lose entanglement and switch chirality (e.g. -2 to 1)
# G5: Only switch chirality (e.g. -1 to 1)
# fGtot: Total number of change of entanglement / Total number of native contacts in this structure
# Total native contact: 1428
 max_g     G1     G2     G3     G4     G5  fGtot
  -1,1      2      0      0      0      0 0.0017
  -1,1      1      0      5      0      0 0.0053
  -1,1      3      0      0      0      0 0.0025
  -1,1      1      0      2      0      0 0.0026
  -1,1      0      0      0      0      0 0.0000
  -1,1      1      0      0      0      0 0.0009
```
- Note that `max_g` is the minimum/maximum ![equation](https://latex.codecogs.com/svg.image?\inline&space;g) obseved in this structure and `fGtot` is normalized by the number of native contacts formed in the current structure. Altenatively, one can use the number of native contacts in the native structure to normalize ![equation](https://latex.codecogs.com/svg.image?\inline&space;G).

#### 4. Basic theory
##### 4.1. Detecting topological entanglements (noncovalent lassos) in a single protein chain
For a native contact (i, j) in a protein structure, the Cα trace from residue i to j was treated as a closed curve in 3D space, resulting two open curves at N-terminus and C-terminus (see Fig. 1). The linking numbers (![equation](https://latex.codecogs.com/svg.image?\inline&space;g_{\text{N}}(i,j)) and ![equation](https://latex.codecogs.com/svg.image?\inline&space;g_{\text{C}}(i,j))) of both the N- and C-terminal open curves entangled with the closed curve (i, j) were calculated by using the partial Gauss double integration proposed in the study of Baiesi et al.[[1]](#1). 

<img src="uploads/img/link_diagram.png" width="350">

**Figure 1**. An example protein topology with linking number +1. The pair residues (i, j) that forms a native contact are hilighted as yellow circles. The closed curve is shown in red. The N- and C- terminal open curves are shown in silver with the entanglement highlighted in blue. The imaginary curve that closes the C-terminal is shown as a green dotted arrow.

For a given structure of a *N*-length protein and the native contact (i, j), the coordinates ![equation](https://latex.codecogs.com/svg.image?\inline&space;\boldsymbol{R}_l) and the gradient ![equation](https://latex.codecogs.com/svg.image?\inline&space;\mathrm{d}\boldsymbol{R}_l) of the point ![equation](https://latex.codecogs.com/svg.image?\inline&space;l) on the curves were calculated as (see Fig. 2)

<img src="https://latex.codecogs.com/svg.image?\inline&space;\left\{&space;\begin{array}{lr}&space;\boldsymbol{R}_l&space;=&space;\frac{1}{2}(\boldsymbol{r}_l&space;+&space;\boldsymbol{r}_{l+1})&space;\\[2mm]&space;\mathrm{d}\boldsymbol{R}_l&space;=&space;\boldsymbol{r}_{l+1}&space;-&space;\boldsymbol{r}_l&space;&space;\end{array}&space;\right.&space;&space;" title="equation" /> (Eq. 1)

where ![equation](https://latex.codecogs.com/svg.image?\inline&space;\boldsymbol{r}_l) is the coordinates of the Cα atom in residue ![equation](https://latex.codecogs.com/svg.image?\inline&space;l). The linking numbers ![equation](https://latex.codecogs.com/svg.image?\inline&space;g_{\text{N}}(i,j)) and ![equation](https://latex.codecogs.com/svg.image?\inline&space;g_{\text{C}}(i,j)) can be calculated as

<img src="https://latex.codecogs.com/svg.image?\inline&space;\left\{&space;\begin{array}{lr}&space;g_{\text{N}}(i,j)&space;=&space;\frac{1}{4\pi}&space;\sum_{m=6}^{i-5}&space;\sum_{n=i}^{j-1}&space;\frac{\boldsymbol{R}_m&space;-&space;\boldsymbol{R}_n}{{|\boldsymbol{R}_m&space;-&space;\boldsymbol{R}_n|}^3}&space;\cdot&space;(\mathrm{d}\boldsymbol{R}_m&space;\times&space;\mathrm{d}\boldsymbol{R}_n)&space;\\[4mm]&space;g_{\text{C}}(i,j)&space;=&space;\frac{1}{4\pi}&space;\sum_{m=i}^{j-1}&space;\sum_{n=j+4}^{N-6}&space;\frac{\boldsymbol{R}_m&space;-&space;\boldsymbol{R}_n}{{|\boldsymbol{R}_m&space;-&space;\boldsymbol{R}_n|}^3}&space;\cdot&space;(\mathrm{d}\boldsymbol{R}_m&space;\times&space;\mathrm{d}\boldsymbol{R}_n)&space;&space;\end{array}&space;\right.&space;&space;" title="equation" /> (Eq. 2)

where we excluded the first 5 points on the N-terminal curve, last 5 points on the C-terminal curve and 4 points before and after the native contact for the purpose of eliminating the error induced by both the high flexibility and contiguity of those tails. The above integrations yield two non-integers, therefore the total linking number for a native contact (i, j) was approximately estimated as ![equation](https://latex.codecogs.com/svg.image?\inline&space;g(i,j)&space;=&space;\text{round}(g_{\text{N}}(i,j))&space;+&space;\text{round}(g_{\text{C}}(i,j))). 

<img src="uploads/img/link_curve_points.png" width="200">

**Figure 2**. Discrete points (blue) defined on the curve formed by C&alpha; atoms (yellow)

We chose the post-translational trajectories of fast mutant CAT III as a test case to exhibit how well the total linking number ![equation](https://latex.codecogs.com/svg.image?\inline&space;g(i,j)) works for detecting the topological entanglements (named as noncovalent lassos). We calculated the maximum ![equation](https://latex.codecogs.com/svg.image?\inline&space;g(i,j)) for every frame of the trajectories and found that the maximum ![equation](https://latex.codecogs.com/svg.image?\inline&space;g(i,j)) (![equation](https://latex.codecogs.com/svg.image?\inline&space;g_{\text{max}})) varies within -2 to 2. We randomly chose a representative structure in each ![equation](https://latex.codecogs.com/svg.image?\inline&space;g_{\text{max}}) case and compared the structure with the corresponding link diagram to show the consistent entanglement patterns in Fig. 3. As shown in Fig. 3 b-f, all the ![equation](https://latex.codecogs.com/svg.image?\inline&space;g_{\text{max}}) values estimated from Eqn. 2 are consistent with those calculated as the sum of all the +1 and -1 crossings in the link diagram (left side in each panel) divided by 2 (see detailed explanation [here](https://en.wikipedia.org/wiki/Linking_number#Computing_the_linking_number)).

<img src="uploads/img/test_g.png" width="600">

**Figure 3**. Test case of g for detecting topological entanglements.
a, The observed maximum ![equation](https://latex.codecogs.com/svg.image?\inline&space;g) values (![equation](https://latex.codecogs.com/svg.image?\inline&space;g_{\text{max}})) in the post-translational trajectories of the fast-mutant CAT III. The link diagrams (left) and the representative structures (right) are shown for each ![equation](https://latex.codecogs.com/svg.image?\inline&space;g_{\text{max}}) values in panel b, c, d, e and f. The closed curves formed by the native contact (yellow balls) are in red and the tail curves that form entanglements are in blue. The rest regions are shown in gray. The directions of those curves (from N-ter to C-ter) are marked in both the link diagrams and the representative structures. The +/- signs that are used to count the linking numbers are labelled near the curve intersections in the link diagrams. The imaginary curves that close the tail curves are shown in green dashed arrows.

##### 4.2. Order parameter ![equation](https://latex.codecogs.com/svg.image?\inline&space;G) used to capture entanglement change within a given structure
We developed an order parameter ![equation](https://latex.codecogs.com/svg.image?\inline&space;G) that reflects the extent of the topological entanglement changes in a given structure compared with the native structure. ![equation](https://latex.codecogs.com/svg.image?\inline&space;G) can be calculated as

<img src="https://latex.codecogs.com/svg.image?\inline&space;G&space;=&space;\frac{1}{M}&space;\sum_{(i,j)}&space;\Theta((i,j)&space;\in&space;nc&space;\&space;\mathrm{and\&space;not}\&space;&space;g(i,j)&space;=&space;g^{\text{native}}(i,j))&space;&space;" title="equation" /> (Eq. 3)

where ![equation](https://latex.codecogs.com/svg.image?\inline&space;(i,&space;j)) is one of the native contacts in the native structure; ![equation](https://latex.codecogs.com/svg.image?\inline&space;nc) is the set of native contacts in the current structure; ![equation](https://latex.codecogs.com/svg.image?\inline&space;g(i,j)) and ![equation](https://latex.codecogs.com/svg.image?\inline&space;g^{\text{native}}(i,j)) are the total linking numbers of the native contact (i, j) in the current and native structures, respectively; ![equation](https://latex.codecogs.com/svg.image?\inline&space;M) is the total number of native contacts in the native structure and the selection function ![equation](https://latex.codecogs.com/svg.image?\inline&space;\Theta) equals 1 when the condition is true and equals 0 when it is false.

![equation](https://latex.codecogs.com/svg.image?\inline&space;G) can be classified into five situations (![equation](https://latex.codecogs.com/svg.image?\inline&space;G1) to ![equation](https://latex.codecogs.com/svg.image?\inline&space;G5)):
- Gain of entanglement and not change chirality, e.g. 0 -> 1, where ![equation](https://latex.codecogs.com/svg.image?\inline&space;|g(i,j)|&space;>&space;|g^{\text{native}}(i,j)|) and ![equation](https://latex.codecogs.com/svg.image?\inline&space;g(i,j)&space;\times&space;g^{\text{native}}(i,j)&space;\geq&space;0);
- Gain of entanglement and change chirality, e.g. -1 -> 2, where ![equation](https://latex.codecogs.com/svg.image?\inline&space;|g(i,j)|&space;>&space;|g^{\text{native}}(i,j)|) and ![equation](https://latex.codecogs.com/svg.image?\inline&space;g(i,j)&space;\times&space;g^{\text{native}}(i,j)&space;<&space;0);
- Lose of entanglement and not change chirality, e.g. 2 -> 1, where ![equation](https://latex.codecogs.com/svg.image?\inline&space;|g(i,j)|&space;<&space;|g^{\text{native}}(i,j)|) and ![equation](https://latex.codecogs.com/svg.image?\inline&space;g(i,j)&space;\times&space;g^{\text{native}}(i,j)&space;\geq&space;0);
- Lose of entanglement and change chirality, e.g. -2 -> 1, where ![equation](https://latex.codecogs.com/svg.image?\inline&space;|g(i,j)|&space;<&space;|g^{\text{native}}(i,j)|) and ![equation](https://latex.codecogs.com/svg.image?\inline&space;g(i,j)&space;\times&space;g^{\text{native}}(i,j)&space;<&space;0);
- Only change chirality, e.g. -1 -> 1, where ![equation](https://latex.codecogs.com/svg.image?\inline&space;|g(i,j)|&space;=&space;|g^{\text{native}}(i,j)|) and ![equation](https://latex.codecogs.com/svg.image?\inline&space;g(i,j)&space;\times&space;g^{\text{native}}(i,j)&space;<&space;0);

#### 5. Reference

<a id="1">[1]</a>: Baiesi, M., Orlandini, E., Seno, F., & Trovato, A. (2017). Exploring the correlation between the folding rates of proteins and the entanglement of their native states. Journal of Physics A: Mathematical and Theoretical, 50(50), 504001. https://doi.org/10.1088/1751-8121/aa97e7


