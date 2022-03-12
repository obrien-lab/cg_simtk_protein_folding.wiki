**Table of contents**

[[_TOC_]]

#### 1. Introduction
This script is used to do silent mutation for a given mRNA sequence and a mutation scheme, such as fastest translation, slowest translation and random.

| Required Module | Required Script | Required Software |
| ------ | ------ | ------ |
| None | None | None |

Source code can be found [here](https://git.psu.edu/yuj179/cg_simtk_protain_folding/-/blob/master/Analysis_protocol/mrna_silent_mutation.pl). A demo of this script can be found [here](https://git.psu.edu/yuj179/cg_simtk_protain_folding/-/tree/master/example/mrna_silent_mutation).

#### 2. Syntax
```bash
perl mrna_silent_mutation.pl
  --sequence | -s <mRNA_seq.txt> for mRNA sequence
  --transtime | -t <Trans_time.dat> for individual codon translation time
  --type | -y <mutation type> can be 'slow', 'fast' and 'random'
  [--help | -h]
```

#### 3. Examples
- Example `mRNA_seq.txt` and `Trans_time.dat` can be found [here](./ribosome_traffic#3-examples-of-input-files).