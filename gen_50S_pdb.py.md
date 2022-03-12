**Table of contents**

[[_TOC_]]

#### 1. Introduction
This script fetches he necessary subunits from .cif file of the ribosome structure and create a pdb file contains the desired sbuunits.

| Required Module | Required Script | Required Software |
| ------ | ------ | ------ |
| [`parmed`](http://parmed.github.io/ParmEd/html/index.html) | None | None |

Source code can be found [here](https://git.psu.edu/yuj179/cg_simtk_protain_folding/-/blob/master/CG_ribosome_parameterization/gen_50S_pdb.py). A demo of this script can be found [here](https://git.psu.edu/yuj179/cg_simtk_protain_folding/-/tree/master/example/gen_50S_pdb).

#### 2. Syntax
```bash
gen_50S_pdb.py
  --ctrlfile | -f <50S.ctrl> Control file for generating 50S pdb
  [--help | -h] Print help information
```
#### 3. Parameters in Control file
| Keywords | Type | Intepretation |
| ------ | ------ | ------ |
| cif_file | string | The file name and path of the target .cif file that contains the ribosome structure. |
| sub_unit | string | A list of the segment names (will be presented in the output pdb file) of the desired subunits, seperated by a blank space. |
| chain_id | string | The list of chain ids of the desired subunits presented in the .cif file.<br>:warning: Must in the same order as `sub_unit` |
| new_chain_id | string | The list of chain ids of the desired subunits that will be presented in the .pdb file. |

#### 4. Examples of Control file
- To fetch the 50S subunits from an *E. coli* ribosome structure [4v9d.cif](https://www.rcsb.org/structure/4V9D):
```
cif_file = 4v9d.cif
sub_unit = PtR 23S 5S L2 L3 L4 L5 L6 L9 L11 L13 L14 L15 L16 L17 L18 L19 L20 L21 L22 L23 L24 L25 L27 L28 L29 L30 L32 L33 L34 L35 L36
chain_id = BV DA DB DC DD DE DF DG DH DI DJ DK DL DM DN DO DP DQ DR DS DT DU DV DW DX DY DZ D0 D1 D2 D3 D4
new_chain_id = A B C D E F G H I J K L M N O P Q R S T U V W X Y Z 0 1 2 3 4 5
```

- To fetch the 60S subunits from a *S. cerevisiae* ribosome structure [6q8y.cif](https://www.rcsb.org/structure/6Q8Y):
```
cif_file = 6q8y.cif
sub_unit = PtR EtR 25S 5S 5.8S L2 L3 L4 L5 L6 L7 L8 L9 L10 L11 L13 L14 L15 L16 L17 L18 L19 L20 L21 L22 L23 L24 L25 L26 L27 L28 L29 L30 L31 L32 L33 L34 L35 L36 L37 L38 L39 L40 L41 L42 L43
chain_id = n m BQ BR BS AW BA BE BI BM BO AA AD BD AG AJ AM AQ AU AX BB BF BH BJ BL AB AE AH AK AN AR AV AY BC BG BK BN BP AC AF AI AL AO AS AP AT
new_chain_id = A B C D E F G H I J K L M N O P Q R S T U V W X Y Z a b c d e f g h i j k l m n o p q r s t
```
