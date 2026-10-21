# Reactant

| parameter  | default   | description  |
|---|---|---|
|  `smiles` * | N/A  | [SMILES](https://en.wikipedia.org/wiki/Simplified_molecular-input_line-entry_system) of the starting well. Required if no structure is given. The 3D structure is generated with RDKit (fixed seed, reproducible); stereo marks in the SMILES are respected, unspecified stereocentres get one reproducible assignment, see [Stereochemistry](Stereochemistry). |
| `structure` * | N/A  | Structure of the starting well, required if no SMILES is given. One vector in which each atom occupies four consecutive elements: the atom symbol followed by the x, the y and the z Cartesian coordinates of the atom. Use coordinates to fix a particular stereoisomer, including cumulene handedness. |
| `charge` * | `0`  | Charge of the PES. |
| `mult` * | N/A | Multiplicity of the PES. 1 is singlet, 2 is doublet, etc. Required. |
| `bimol` * | `0` | Whether or not the starting point is a bimolecular reaction. (under development)  |
| `cluster` * | `0` | `1`: the reactant is a molecular cluster, e.g. a molecule with solvent molecules around it. Hydrogen bonds are added to the connectivity, and the fragments are joined by extra bonds until the cluster is one connected structure; the bond matrix is kept through the optimizations, and the first well may optimize to a different connectivity. (under development) |
| `solute` * | `[]` | With `cluster: 1`, the atom indices (zero-indexed) of the solute. Only reactions that involve at least one solute atom are searched. |
