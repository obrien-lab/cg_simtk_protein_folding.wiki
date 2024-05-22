#### 1. Introduction
This script is designed to cluster the changes of entanglement and find the representative entangled structure for each group. This includes the representative changes of entanglement and the representative structure that contains unique combinations of entanglement changes.
<br> :warning: Clustering the entanglement changes across a large number of structures is memory-intensive. 

| Required Module | Required Script | Required Software |
| ------ | ------ | ------ |
| `numpy`<br>`scipy`<br>[`mdtraj`](http://mdtraj.org/)<br>[`parmed`](http://parmed.github.io/ParmEd/html/index.html)<br>[`pandas`](https://pandas.pydata.org/)<br>[`matplotlib`](https://matplotlib.org/) | [`backmap.py`](./backmap.py) | None |

Source code can be found [here](../blob/master/Analysis_protocol/find_representative_chg_ent.py).

#### 2. Syntax
```bash
python find_representative_chg_ent.py 
  --data | -d <.PKL FILES> for entanglement analysis
  --psf | -p <INPUT.PSF> for the CG protein structure 
  --traj_dir_prefix | -t <TRAJECTORY> directory prefix for 
                         entanglement analysis.
  [--classify_key | -k] <KEY> for classifying changes of entanglements.
                        Default "linking_number".
  [--cluster_data | -c] <CLUSTER.NPZ> for pre-calculated clusters.
                        Default is None, do clustering from -d data.
  [--viz | -v] <0 or 1> 0: Do not generate VMD visualization 
               scripts; 1: Generate VMD visualization scripts; 
               Default 1.
  [--top_struct | -s] <CUTOFF> for unique entangled structure visualization.
                      An integer >= 1 means the number of top structures;
                      A number < 1 means the probability cutoff 
                      (skip lower probability); Default 0.01.
  [--backmap | -b] <0 or 1> 0: Do not backmap; 1: Backmap;
                   Default 1. Invalid when --viz=0.
  [--ref_AA_pdb | -r] <REFERENCE.PDB> for backmapping; 
                      Invalid when --viz=0. No default value.
```
#### 3. Example
- To cluster the entanglement changes saved in the pkl files in ./chg_ent_analysis/ that were previously analyzed using [`find_chg_ent.py`](./find_chg_ent.py.md) and based on the key "linking_number":
  ```bash
  find_representative_chg_ent.py -d "./chg_ent_analysis/*.pkl" -p ../setup/1zmr_model_clean_ca.psf -t ../prod_traj_reduce_saving/ -r ../setup/1zmr_model.pdb -k "linking_number" 
  ```
- The above command will create 5 files and 2 folders. Their names are all followed by the cluster key, e.g., "linking_number" in this case.
  1. `rep_chg_ent_linking_number.csv` Representative entanglement changes saved in a csv file. For example:
    
      | State ID | Keywords | Trajectory | Frame | Native Contact (Residue Index) | Ref N-ter Crossing | Ref C-ter Crossing | N-ter Crossing | C-ter Crossing | Ref N-ter GLN | Ref C-ter GLN | N-ter GLN | C-ter GLN | Ref N-ter Linking Number | Ref C-ter Linking Number | N-ter Linking Number | C-ter Linking Number |
      | ------ | ------ | ------ | ------ | ------ | ------ | ------ | ------ | ------ | ------ | ------ | ------ | ------ | ------ | ------ | ------ | ------ |
      | 1 | ['L#C#', 'L#C~', 0, -1] | /storage/group/epo2/default/yuj179/single_synonymous_mutation/ecPGK/Tq/prod_traj_reduce_saving/323_prod.dcd | 6626 | (120, 146) | [] | ['+150'] | [] | ['-154'] | 0.228725272056799 | 0.455013277504519 | 0.247382459561484 | -0.645080787887933 |  0 | 1 | 0 | -1 |
      | 2 | ['L#C#', 'L#C~', 0, -1] | /storage/group/epo2/default/yuj179/single_synonymous_mutation/ecPGK/Tq/prod_traj_reduce_saving/308_prod.dcd | 6604 | (50, 103) | [] | ['+107'] | [] | ['-161'] | 0.110821935035502 | 0.550827042400051 | 0.101188494737326 | -0.509365533673677 | 0 | 1 | 0 | -1 |
      | 3 | ['L#C#', 'L#C~', 0, -1] | /storage/group/epo2/default/yuj179/single_synonymous_mutation/ecPGK/Tq/prod_traj_reduce_saving/117_prod.dcd | 6600 | (53, 100) | [] | ['+107'] | [] | ['-109'] | 0.191480502092478 | 0.69036532593357 | 0.111270208178125 | -0.777883522189016 | 0 | 1 | 0 | -1 |
      | 4 | ['L#C#', 'L+C#', -1, 1] | /storage/group/epo2/default/yuj179/single_synonymous_mutation/ecPGK/Tq/prod_traj_reduce_saving/96_prod.dcd | 6606 | (264, 313) | ['-257'] | [] | ['-258'] | ['+318'] | -0.824492020027033 | 0.375612738437866 | -0.695398121742799 | 0.636446202980559 | -1 | 0 | -1 | 1 |
      | 5 | ['L#C#', 'L+C#', 0, -1] | /storage/group/epo2/default/yuj179/single_synonymous_mutation/ecPGK/Tq/prod_traj_reduce_saving/866_prod.dcd | 6611 | (5, 161) | [] | [] | [] | ['-381'] | 0 | -0.171559651579261 | 0 | -0.572350511366963 | 0 | 0 | 0 | -1 |

      ...

      This is a summary of the fingerprint of representative entanglement changes. 
      - `State ID` is the unique ID for each entanglement change. 
      - `Keywords` is the list of keywords used to group the entanglement changes, which is the N-ter and C-ter change codes followed by the cluster key, e.g., "linking_number" in this case. 
      - `Trajectory` is the path to the simulation trajectory file. 
      - `Frame` is the frame index (starts from 0) where the representative entanglement change is found.
      - All the other columns are the fingerprint of representative entanglement changes, which are described [here](./find_chg_ent.py.md).

  2. `chg_ent_struct_linking_number.csv` Representative structures that contain unique entanglement changes, saved in a csv file. For example:

      | State ID | Rep_chg_ents | Num of structures | Probability | Rep trajectory | Rep frame | Max Q | Median Q |
      | ------ | ------ | ------ | ------ | ------ | ------ | ------ | ------ |
      | 1 | [] | 37753 | 0.563477611940299 | /storage/group/epo2/default/yuj179/single_synonymous_mutation/ecPGK/Tq/prod_traj_reduce_saving/751_prod.dcd | 6604 | 0.858348968105066 | 0.75515947467167 |
      | 2 | [85] | 7618 | 0.113701492537313 | /storage/group/epo2/default/yuj179/single_synonymous_mutation/ecPGK/Tq/prod_traj_reduce_saving/270_prod.dcd | 6640 | 0.848968105065666 | 0.75515947467167 |
      | 3 | [19, 44, 56] | 2909 | 0.0434179104477612 | /storage/group/epo2/default/yuj179/single_synonymous_mutation/ecPGK/Tq/prod_traj_reduce_saving/612_prod.dcd | 6619 | 0.816135084427767 | 0.725140712945591 |
      | 4 | [3] | 1255 | 0.0187313432835821 | /storage/group/epo2/default/yuj179/single_synonymous_mutation/ecPGK/Tq/prod_traj_reduce_saving/29_prod.dcd | 6604 | 0.733583489681051 | 0.524390243902439 |
      | 5 | [20, 44] | 1069 | 0.015955223880597 | /storage/group/epo2/default/yuj179/single_synonymous_mutation/ecPGK/Tq/prod_traj_reduce_saving/104_prod.dcd | 6617 | 0.75422138836773 | 0.666979362101313 |

      ...

      This is a summary of the representative structures that contain unique entanglement changes.
      - `State ID` is the unique ID for each structure. 
      - `Rep_chg_ents` is the list of entanglement change IDs that are listed in the file `rep_chg_ent_linking_number.csv`. An empty list `[]` means there is no change in entanglements found in this cluster.
      - `Num of structures` is the number of structures in this cluster.
      - `Probability` is the fraction of structures in this cluster over all structures in the simulation.
      - `Rep trajectory` is the path to the simulation trajectory file that contain this representative structure. 
      - `Rep frame` is the frame index (starts from 0) where the representative structure is found.
      - `Max Q` is the maximum Q (fraction of contact) found in this cluster.
      - `Median Q` is the median Q found in this cluster.

  3. `cluster_data_linking_number.npz` A file contains essential data in the clustering process. The data can be read by using `-c` flag when running this code to save time if the clusters have been computed previously. It contains the following keys:

      - `chg_ent_fingerprint_list` All fingerprints of entanglement changes at each frame in each trajectory.
      - `Q_list` Fraction of native contact at each frame in each trajectory computed as ![equation](https://latex.codecogs.com/svg.image?\inline&space;\frac{1}{2M}\sum_{i=0}^{5}G_i), where M is the total number of native contacts found in the reference structure and ![equation](https://latex.codecogs.com/svg.image?\inline&space;G_i) is the number of changes in different types defined [here](./find_chg_ent.py.md).
      - `chg_ent_keyword_dict` A dictionary of trajectory index, frame index and native contacts that is grouped based on the keywords.
      - `chg_ent_keyword_list` A list of the keywords.
      - `idx2trajfile` A list maps the trajectory index to the file path.
      - `idx2frame` A list maps the trajectory index to the list of frames analyzed in that trajectory.
      - `ent_cluster_data` A dictonary of group keywords => a list of clusters that contains trajectory index, frame index and native contacts for each entanglement change.
      - `ent_cluster_tree` A list saving the group of cluster ids produced in each intermediate clustering step.
      - `rep_chg_ent_list` A list of representative entanglement chnages with its trajectory index, frame index and native contacts.
      - `dtrajs` Discrete trajectories, each frame is a combinations of entanglement changes.
      - `rep_chg_ent_dtrajs` Discrete trajectories, each frame is a dictionary of a list containing fingerprints of representative entanglement changes.
      - `sorted_chg_ent_structure_keyword_list` A sorted list of the combinations of entanglement changes.
      - `chg_ent_structure_cluster_data` A dictionary of unique combination of entanglement changes => a list of trajectory indices and frame indices.
      - `rep_struct_data` Trajectory and frame indices of the representative structure for each unique combination of entanglement changes.

  4. `chg_ent_linking_number_distribution.pdf` A graph of the loop and crossing residue distribution for clustered entanglement changes.
  5. `cluster_tree_linking_number.dat` A text file containing the group of cluster ids produced in each intermediate clustering step.
  6. `./viz_rep_chg_ent_linking_number/` A folder saving the backmapped all-atom structures and correponding vmd visulaization scripts for each representative entanglement changes.
  7. `./viz_chg_ent_struct_linking_number_0.0100/` A folder saving the backmapped all-atom structures and correponding vmd visulaization scripts for each representative structure of a unique combination of entanglement changes. By default, only top 1% structures are shown.

#### 4. Basic theory
Clustering analyses can be carried out for those entanglement changes (identified using [`find_chg_ent.py`](./find_chg_ent.py.md)) sharing the same status sequentially, considering N-terminal crossing residues, C-terminal crossing residues, loop location, and crossing contamination. An agglomerative clustering approach was employed for crossing residues and loop location clustering. 

For crossing residues on the N or C terminal tail, the pairwise distance for loops *m* and *n* is defined as 

<img src="https://latex.codecogs.com/svg.image?&space;d_{mn}^{Crossing}=\max{\left\{d_{mn}^{ref},d_{mn}\right\}}" title="equation" /> &nbsp;&nbsp;&nbsp;(Eq. 1)

where ![equation](https://latex.codecogs.com/svg.image?\inline&space;d_{mn}^{ref}) and ![equation](https://latex.codecogs.com/svg.image?\inline&space;d_{mn}) are the absolute difference between the median crossing residue indices of loops *m* and *n* in the crystal structure and the predicted structure, respectively. If a loop lacks crossing residues, the median index is assigned -1. If one loop lacks crossing residues while the other has them, ![equation](https://latex.codecogs.com/svg.image?\inline&space;d_{mn}^{ref}) or ![equation](https://latex.codecogs.com/svg.image?\inline&space;d_{mn}) will be automatically assigned to 10 residues. Clustering utilized the "average" linkage method, and clusters were finalized at a distance cutoff of 20 residues. 

For loop location, the pairwise distance for loops *m* (![equation](https://latex.codecogs.com/svg.image?\inline&space;L_{m})) and *n* (![equation](https://latex.codecogs.com/svg.image?\inline&space;L_{n})) is defined as 

<img src="https://latex.codecogs.com/svg.image?d_{mn}^{Loop}=\left\{\begin{matrix}0.5,&L_{m}\subseteq&space;L_{n}\;\textrm{or}\;L_{n}\subseteq&space;L_{m}\\\frac{\max{\left\{L_{m}\cup&space;L_{n}\right\}}-\min{\left\{L_{m}\cup&space;L_{n}\right\}}&plus;1}{\left|L_{m}\right|&plus;\left|L_{n}\right|},&\textrm{else}\\\end{matrix}\right." title="equation" /> &nbsp;&nbsp;&nbsp;(Eq. 2)

where ![equation](https://latex.codecogs.com/svg.image?\inline&space;\left|L_{m}\right|) is the length of the loop *m* and ![equation](https://latex.codecogs.com/svg.image?\inline&space;L_{m}\cup&space;L_{n}) is the combined set of the loop residue indices. The distance equals 1.0 when two loops are adjacent, becomes less than 1.0 when they overlap, and greater than 1.0 when they are distant. Clustering utilized the "average" linkage method, and clusters were finalized at a distance cutoff of 1.0. 

The last clustering analysis for "crossing contamination" aimed to separate two loops where one involves crossing residues of the other (e.g., loop (10, 20) is contaminated by the crossing residue 15 of another loop). The pairwise distance between loops *m* and *n* is defined as 

<img src="https://latex.codecogs.com/svg.image?d_{mn}^{Contamination}=\max{\left\{d(L_{m},k_{1}^{n}),\;d(L_{m},k_{2}^{n}),\;...,\;d(L_{m},k_{N_{n}}^{n}),\;d(L_{n},k_{1}^{m}),\;...,\;d(L_{n},k_{N_{m}}^{m})\right\}}" title="equation" /> &nbsp;&nbsp;&nbsp;(Eq. 3)

where ![equation](https://latex.codecogs.com/svg.image?\inline&space;d(L_{m},k_{s}^{n})) is the distance reflecting how deep the loop ![equation](https://latex.codecogs.com/svg.image?\inline&space;L_{m}) is contaminated by the *s*-th crossing residue ![equation](https://latex.codecogs.com/svg.image?\inline&space;k_{s}^{n}) of the loop ![equation](https://latex.codecogs.com/svg.image?\inline&space;L_{n}). It is defined as 

<img src="https://latex.codecogs.com/svg.image?d\left(L_{m},k_{s}^{n}\right)=\left\{\begin{matrix}\frac{\min{\left\{j_{m}-k_{s}^{n},\;k_{s}^{n}-i_{m}\right\}}}{j_{m}-i_{m}}&i_{m}\leq&space;k_{s}^{n}\leq&space;j_{m}\\0,&\textrm{else}\\\end{matrix}\right." title="equation" /> &nbsp;&nbsp;&nbsp;(Eq. 4)

Based on this pairwise distance, we performed a divisive clustering, followed by an agglomerative clustering for the loops. In divisive clustering, loops were divided into subsets where the distance between two loops in the same subset was less than a cutoff of 0.1 (i.e., the maximum contamination depth is less than 10% of the loop length). Agglomerative clustering using the "complete" linkage was then applied on these subsets, and the final clusters were chosen at the cutoff of 0.1. In the agglomerative clustering approach performed in all the steps, *permuCLUSTER* algorithm [[1]](#1) was employed to mitigate the impact of input order, with 100 permutations.


#### 5. Reference
<a id="1">[1]</a>: van der Kloot, W. A., Spaans, A. M. J., & Heiser, W. J. (2005). Instability of Hierarchical Cluster Analysis Due to Input Order of the Data: The PermuCLUSTER Solution. Psychological Methods, 10(4), 468–476. https://doi.org/10.1037/1082-989X.10.4.468



