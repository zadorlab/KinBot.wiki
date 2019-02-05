# Running KinBot

## Input
Make a json file (e.g. called input.json) in the directory where the calculations will be run.
The json dictionary lists the options and parameters of the KinBot run. Note that when possible, KinBot assumes defaults.

This is an example input:
```
{
"title":"pentyl_pes",
"queuing" : "slurm",
"queue_name" : "normal",
"charge" : 0,
"mult" : 2,
"method" : "b3lyp",
"basis" : "6-31+g*",
"qc" : "gauss",
"conformer_search" : 0,
"reaction_search" : 1,
"rotor_scan" : 0,
"high_level" : 0,
"pes" : 1,
"homolytic_scissions" : 0,
"barrier_threshold" : 50.0,
"ppn" : 4,

"smiles" : "[CH2]CCCC"
}
```

## General Parameters

| parameter  | default  | use  | description  |
|---|---|---|---|
| title  | N/A  | Required  | Title of the current KinBot run  |
| verbose  | 0  | Optional  | Print verbose information to the log file  |

## Reactant Information

| parameter  | default  | use  | description  |
|---|---|---|---|
| smiles  | N/A  | Required if no structure is given  | SMILES of the starting well  |
| structure  | N/A  | Required if no smiles is given  | Structure of the starting well written in one vector in which each atom occupies four consecutive elements: the atom symbol followed by the x, the y and the z Cartesian coordinates of the atom.  |
| charge  | 0  | Optional  | Charge of the PES  |
| mult  | 0  | Required  | Multiplicity of the PES  |

## Request Actions

| parameter  | default  | use  | description  |
|---|---|---|---|
| reaction_search  | 1  | Optional  | Boolean tells whether to search for reactions  |
| families  | [‘all’]  | Optional  | List of the reaction types to use in the reaction search. If ‘all’ is put in the list, all of the families are used. The reaction families are shown here XXXXXXXXXXXXXX.  |
| homolytic_scissions  | 0  | Optional  | Break all single non-cyclic bonds and calculate the energies of the products which are showed on the final plots  |
| barrier_threshold  | 0.0  | Required  | Barrier threshold energy in kcal mol<sup>-1</sup> above which barriers are neglected.  |