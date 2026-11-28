# Crepine meshes (CRANTb)

The crepine (CRE) of the CRANTb ant brain as a neuroglancer precomputed segmentation with meshes. It is kept apart
from the lab mesh repo (haberkernlab_mesh_repo) for now.

| ID | name |
| --- | --- |
| 1 | crepine_left |
| 2 | crepine_right |

- Grid: 800 x 800 x 840 nm voxels, voxel offset 160 120 19 (the lab meshes' grid).
- Built by crantpy_analysis `mesh_creation/cre_meshes.py`, run `20261128_015439_core`, from synapses_v3_clean at
  materialization 560. The mesh-creation suite's `tiff-to-mesh` made the meshes.
- Definition: the neuropil where the arbors of Fx, MBON and FBt neurons overlap, cut by the population share of
  those neurons. Each mesh is the robust core: the voxels included by at least 8 of 10 builds with different settings.
- Volumes: 36,622 µm³ (left) and 37,835 µm³ (right).
- Inside each mesh: 93% / 97% of the Fx synapse sides, 92% / 81% of MBON, 96% / 86% of FBt (left / right).
- The border is approximate. Against the surrounding protocerebrum it is a population cut, not a glial or fibre
  boundary; the hemibrain likewise scores its CRE borders among its least defined.
