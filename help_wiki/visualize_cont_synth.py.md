**Table of contents**

[[_TOC_]]

#### 1. Introduction
This script is used to generate a movie for the continuous synthesis process simulated by using [`continuous_synthesis_v6.py`](./continuous_synthesis_v6.py).

| Required Module | Required Script | Required Software |
| ------ | ------ | ------ |
| [`mdtraj`](http://mdtraj.org/)<br>[`parmed`](http://parmed.github.io/ParmEd/html/index.html) | [`backmap.py`](./backmap.py)<br>`render_ecoli_RNC.tcl`<br>`render_yeast_RNC.tcl` | [`imagemagick`](https://imagemagick.org/index.php)<br>[`vmd`](https://www.ks.uiuc.edu/Research/vmd/) |

Source code can be found [here](https://git.psu.edu/yuj179/cg_simtk_protain_folding/-/blob/master/Continuous_synthesis_protocol/visualize_cont_synth.py). 

#### 2. Syntax
```bash
visualize_cont_synth.py
  <aa.pdb> Absolute path to the all-atom reference structure that will be used to backmap.
  <ribo_psf> Absolute path to the coarsed-grained ribosome psf file.
  <ribo_cor> Absolute path to the coarsed-grained ribosome cor file.
  <render_script> Absolute path to the tcl rendering script for vmd.
  <traj_id> for visualizing the target trajectory.
  <start_nc_id> The starting nascent chain length for visualization. 
                The chain length longer than 9 is recommonded.
  <0 | 1 | 2> Specify one of them to define the job type.
              0: Visualize both continuous synthesis and ejection & dissociation processes;
              1: Only visualize the continuous synthesis;
              2: Only visualize the ejection & dissociation process;
              Default is 0.
```
#### 3. Example of the output
Below is a video of the entire continuous synthesis process using this protocol for synthesizing Firfly luciferase (550 residue long) on the *E.coli* ribosome (time is shown in the experimental timescale) rendered by `render_ecoli_RNC.tcl`:

https://user-images.githubusercontent.com/68128126/158034927-2c6f2430-b8c8-4669-9704-bb75929080ae.mp4

The large subunit of ribosome is shown in silver; The tail of tRNA  is shown in orange; The nascent chain is represented as Cartoon and colored according to the secondary structures; The flexible region of ribosomal protein L24 is shown in green. Only the last frame of the trajectory for each synthesis step at each NC length is shown in this video.
