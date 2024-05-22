#### 1. Introduction
This script is designed to detect alterations in entanglements (non-covalent loops) within a simulation trajectory when compared to a reference structure, typically the native (crystal) structure. It differs from [`calc_entanglement_number.pl`](./calc_entanglement_number.pl) by providing a more precise identification of loop and crossing residues. However, it operates at a slower pace compared to `calc_entanglement_number.pl`. If you're primarily interested in the overall degree of changes across a large set of simulation structures and not the specific details of non-covalent lassos, it's recommended to use `calc_entanglement_number.pl`. Otherwise, if you require more accurate and detailed information about non-covalent lassos and their changes, this script is the better choice.

| Required Module | Required Script | Required Software |
| ------ | ------ | ------ |
| `numpy`<br>`scipy`<br>[`mdtraj`](http://mdtraj.org/)<br>[`parmed`](http://parmed.github.io/ParmEd/html/index.html)<br>[`topoly`](https://topoly.cent.uw.edu.pl/) | None | None |

Source code can be found [here](../blob/master/Analysis_protocol/find_chg_ent.py).

#### 2. Syntax
```bash
python find_chg_ent.py 
    --psf | -p <INPUT.PSF> for the protein structure
    --ref | -c <REFERENCE> coordinates file recognized by parmed
    --traj | -t <TRAJECTORY> for analysis, recognized by mdtraj
    [--begin | -b] <START STEP> to split trajectory. 
                        Default is 0. Can have a negative value.
    [--end | -e] <END STEP> to split trajectory. 
                      Default is the end frame.
    [--stride | -s] <STRIDE> for frame selection. Default is 1.
    [--mask | -k] <AMBER MASK> for a subset of atoms to do the calculation. 
                         Default is all atoms. Index starts from 1.
                         Example MASK: 
                         ':1-45' for selection from resid 1 to 45;
                         ':1,3,5-9' for selection of resid 1, 3 
                         and from 5 to 9.
                         ':1-30@CA' for selection of CA atoms from
                         resid 1 to 30.
    [--outdir | -o] <DIRECTORY> for the outputs. Default is the directory
                                of your trajectories
    [--restart | -r] <0 or 1> 0: Do not restart calculation; 1: Restart 
                              calculation. Default is 0.
    [--help | -h]

```
#### 3. Example
- To identify changes in entanglements for the last 10-ns frames (last 67 frames) in the trajectory:
  ```bash
  find_chg_ent.py -p ../setup/1zmr_model_clean_ca.psf -c ../setup/1zmr_model_clean_ca.cor -t ../prod_traj_reduce_saving/1_prod.dcd -o ./chg_ent_analysis/ -b -67 -s 1 -r 1
  ```
- The above command will output two files in folder `./chg_ent_analysis/`: `1_prod_ent.pkl` and `1_prod_G.dat`.
  - `1_prod_ent.pkl` includes the detailed information of non-covalent lasso identified in the reference structure and in each frame, as well the changes. Users can use the following python functions to retrieve these information from the pkl file:
    ```python
    def load_pickle(filename):
        data = []
        with open(filename, 'rb') as fr:
            try:
                while True:
                    data.append(pickle.load(fr))
            except EOFError:
                pass
        data_dict = {}
        for da in data:
            data_dict.update(da)
        return data_dict
    ```
    The dictionary `data_dict` has a key `'ref'` for the reference structure. The other keys are the frame indices (integer). Each value is a dictionary that has keys `'ent_fingerprint'`, `'chg_ent_fingerprint'`, `'G_dict'` and `'G'`. 
    - `'ent_fingerprint'` contains entanglement fingerprint for a native comtact (loop). For example, in the reference structure, the native contact (267, 316) has the following entanglement fingerprint:
      ```python
      > data_dict['ref']['ent_fingerprint'][(267, 316)]
      >
      {'GLN': [-0.8566778684626731, 0.38085875463868263],
       'crossing_resid': [[256], []],
       'crossing_pattern': ['-', ''],
       'linking_number': [-1, 0],
       'native_contact': [267, 316],
       'surrounding_resid': [[253,
         254,
         255,
         256,
         257,
         258,
         270,
         271,
         272,
         273,
         282,
         284,
         285,
         286,
         287,
         289],
        []]}
      ```
      In the fingerprint, `'GLN'` is the Gaussian linking number computed using the Eq. 2 [here](./calc_entanglement_number.pl#41-detecting-topological-entanglements-noncovalent-lassos-in-a-single-protein-chain), `'crossing_resid'` is the crossing residue, `'crossing_pattern'` is the chirality of the crossings, `'linking_number'` is the sum of crossing chiralities, `'native_contact'` is the native contact residues forming the loop, and `'surrounding_resid'` is the surrounding residues within 8 Angstrom from the crossing residues. All values are a list of two lists, refering to N- and C-terminal tails.
    - `'chg_ent_fingerprint'` contains fingerprint of entanglement changes for a native comtact (loop). For example, in the frame #6661, the native contact (267, 316) has the following entanglement fingerprint:
      ```python
      > data_dict[6661]['ent_fingerprint'][(267, 316)]
      > 
      {'GLN': [-0.1950360202409954, 0.40138207852044694],
       'crossing_resid': [[], []],
       'crossing_pattern': ['', ''],
       'linking_number': [0, 0],
       'native_contact': [267, 316],
       'surrounding_resid': [[], []]}
      ```
      If you compare this fingerprint with that in the reference structure, you will see frame #6661 losed the crossing at the N-terminal tail. You can find this change in `'chg_ent_fingerprint'`:
      ```python
      > data_dict[6661]['chg_ent_fingerprint'][(267, 316)]
      > 
      {'type': ['loss of linking number & no change of linking chirality', 'no change'],
       'code': ['L-C#', 'L#C#'],
       'GLN': [-0.1950360202409954, 0.40138207852044694],
       'crossing_resid': [[], []],
       'crossing_pattern': ['', ''],
       'linking_number': [0, 0],
       'native_contact': [267, 316],
       'surrounding_resid': [[], []],
       'ref_GLN': [-0.8566778684626731, 0.38085875463868263],
       'ref_crossing_resid': [[256], []],
       'ref_crossing_pattern': ['-', ''],
       'ref_linking_number': [-1, 0],
       'ref_native_contact': [267, 316],
       'ref_surrounding_resid': [[253,
         254,
         255,
         256,
         257,
         258,
         270,
         271,
         272,
         273,
         282,
         284,
         285,
         286,
         287,
         289],
        []]}
      ```
      This is a combination of the fingerprints from this structure and the reference structure. All the keys start with 'ref_' refer to the reference structure. For a reference structure there is no such information, i.e., `data_dict['ref']['chg_ent_fingerprint'] == None`.
      The types of changes are represented by the following codes: 'L' = 'Linking number'; 'C' = 'Chirality'; '+' = 'Gain'; '-' = 'Loss'; '\~' = 'Switch'; '#' = 'No change'. For example, a change with a code "L+C\~" refers to a "Gain of entanglement with a switched chirality".
    - `'G_dict'` contains the number for each change code found in the structure. For example, at frame #6661
      ```python
      > data_dict[6661]['G_dict']
      > {'L-C~': 0, 'L-C#': 2, 'L+C~': 0, 'L+C#': 0, 'L#C~': 0, 'L#C#': 1630}
      ```
      In the reference structure, there is no such information, i.e., `data_dict['ref']['G_dict'] == None`.
    - `'G'` is the updated order parameter ![equation](https://latex.codecogs.com/svg.image?\inline&space;G) differing from the parameter defined [here](./calc_entanglement_number.pl#42-order-parameter--used-to-capture-entanglement-change-within-a-given-structure). See Eq. 1 for details.

  - `1_prod_G.dat` is a text file containing the information of `'G_dict'` and `'G'` at each frame. For example:
    ```
    # G1: L-C~, loss of linking number & switched linking chirality
    # G2: L-C#, loss of linking number & no change of linking chirality
    # G3: L+C~, gain of linking number & switched linking chirality
    # G4: L+C#, gain of linking number & no change of linking chirality
    # G5: L#C~, no change of linking number & switched linking chirality
    # G6: L#C#, loop formed & no change
    # G: Number of change of entanglement (G1+...+G5) / (2 x Number of native contacts in reference structure)
    # Number of native contact in the reference structure: 1066
    Frame        G1    G2    G3    G4    G5    G6    G     
    6600         0     2     0     0     0     1656  0.0009
    6601         0     0     0     0     0     1596  0.0000
    6602         0     0     0     0     0     1558  0.0000
    6603         0     0     0     0     0     1574  0.0000
    6604         0     1     0     0     0     1561  0.0005
    6605         0     4     0     0     0     1656  0.0019
    6606         0     4     0     0     0     1598  0.0019
    6607         0     1     0     0     0     1649  0.0005
    6608         0     3     0     0     0     1585  0.0014
    6609         0     1     0     0     0     1589  0.0005
    6610         0     0     0     0     0     1554  0.0000
    ```

- <b>Residue indices</b> are saved in the pkl file, which starts from 0.

#### 4. Basic theory
Initially, for the reference structure, we identified native entanglements formed across all native contacts via [`topoly`](https://topoly.cent.uw.edu.pl/). We recorded the loop position (i, j) and the crossing residues (k1, k2, …, kN) along with their chirality (+ or -) for each of the two tails. We excluded trivial crossings where the same residue or adjacent residues (within 2 residues) pierce the loop multiple times. Using the same protocol, we identified entanglements in simulation structures only for native contacts with a Gaussian linking number ≥ 0.5 or that established a native entanglement. The changes in entanglement for a loop in the simulation structure were determined by comparing linking numbers and chirality of each tail with those in the crystal structure. We consider a non-trivial change in the absolute linking number (abs(`linking_number`)) only if abs(abs(`GLN`) - abs(`ref_GLN`)) ≥ 0.2. The status is denoted in the format ‘L\*C\*’, where ‘L’ indicates absolute linking number and ‘C’ indicates chirality. In the notation, there are two ‘\*’ symbols, which refer to the changes in absolute linking number and chirality, respectively. Changes in absolute linking number can be no change (#), gain (+), or loss (-), while changes in chirality can be no change (#) or switching (\~). For example, if a closed loop had 0 linking number for both tails in the crystal structure but gained linking number to +1 and -1 for N-terminal and C-terminal tails, respectively, the status of this loop will be denoted as \[L+C\~, L+C\~\]. 

The changes are counted though all native contacts and both tails, and then categorized as
- G1: L-C~, loss of linking number & switched linking chirality
- G2: L-C#, loss of linking number & no change of linking chirality
- G3: L+C~, gain of linking number & switched linking chirality
- G4: L+C#, gain of linking number & no change of linking chirality
- G5: L#C~, no change of linking number & switched linking chirality
- G6: L#C#, loop formed & no change

The updated order parameter ![equation](https://latex.codecogs.com/svg.image?\inline&space;G) is computed as

<img src="https://latex.codecogs.com/svg.image?&space;G=\frac{1}{2M}\sum_{i=1}^{5}G_i" title="equation" /> &nbsp;&nbsp;&nbsp;(Eq. 1)

Here, ![equation](https://latex.codecogs.com/svg.image?\inline&space;M) is the total number of native contacts in the reference structure. We normalized the total number of changes by 2 times M because each native contacts can at maximum have 2 changes in both tails. This equation has the same physical meaning as Eq. 3 [here](./calc_entanglement_number.pl#42-order-parameter--used-to-capture-entanglement-change-within-a-given-structure). The only difference is how we identify the change. In this updated version, we check the changes in linking number that is directly identified as the thread piercing via [`topoly`](https://topoly.cent.uw.edu.pl/), while in the old version we used the rounded Gaussian linking number, which is less accurate. 

#### 5. Reference




