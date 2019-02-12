# Input and Keywords

## Input
Make a json file (e.g. called input.json) in the directory where the calculations will be run.
The json dictionary lists the options and parameters of the KinBot run. When a default parameter value is defined, the keywords are optional. 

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

| parameter  | default  | description  |
|---|---|---|
| title  | N/A  |  Title of the KinBot run. Required. |
| verbose  | 0  | Print verbose information to the log file  |

## Reactant Information

| parameter  | default   | description  |
|---|---|---|
| smiles  | N/A  | [SMILES](https://en.wikipedia.org/wiki/Simplified_molecular-input_line-entry_system) of the starting well. Required if no structure is given.   |
| structure  | N/A  | Required if no smiles is given  | Structure of the starting well written in one vector in which each atom occupies four consecutive elements: the atom symbol followed by the x, the y and the z Cartesian coordinates of the atom.  |
| charge  | 0  | Charge of the PES. |
| mult  | N/A | Multiplicity of the PES. 1 is singlet, 2 is doublet, etc.  |

## Request Actions Taken by KinBot

| parameter  | default  | description  |
|---|---|---|
| reaction_search  | 1  | 1: search for reactions, 0: do not. |
| families  | [‘all’]  | List of the reaction types to use in the reaction search. If ‘all’ is put in the list, all of the families are used. Otherwise it is possible to choose any number from the following list: 'intra_H_migration', 'intra_H_migration_suprafacial', 'intra_R_migration', 'intra_OH_migration', 'cpd_H_migration', 'Intra_RH_Add_Endocyclic_F', 'Intra_RH_Add_Endocyclic_R', 'Cyclic_Ether_Formation', 'Intra_RH_Add_Exocyclic_F', 'Intra_RH_Add_Exocyclic_R', 'Retro_Ene', 'Intra_R_Add_Endocyclic_F', 'Intra_R_Add_ExoTetCyclic_F', 'Intra_R_Add_Exocyclic_F', 'Korcek_step2', 'r22_cycloaddition', 'r12_cycloaddition', 'r12_insertion_R', 'r13_insertion_CO2', 'r13_insertion_ROR', 'Diels_alder_addition', 'Intra_Diels_alder_R', 'ketoenol', 'HO2_Elimination_from_PeroxyRadical', 'R_Addition_COm3_R', 'R_Addition_MultipleBond', '12_shift_S_F', '12_shift_S_R', 'R_Addition_CSm_R', 'r13_insertion_RSR'  |
| homolytic_scissions  | 0  |  Break all single non-cyclic bonds and calculate the energies of the products which are showed on the final plots  |
| barrier_threshold  | 100.0  | Maximum electronic energy (i.e., no ZPE is included) in kcal mol<sup>-1</sup> above which barriers are neglected and the search for products is terminated. |
| scan_step | 30 | Number of scan points for reaction families where no geometry template is given but rather the TS is searched for via scanning the energy as a function of the bond length of two atoms
| pes | 0 | 0: search only for the reactions of the starting well, 1: explore the full multiwell PES.
| simultaneous_kinbot | 5 | Maximum number of simultaneous kinbot runs during a full pes search
| high_level | 0 | 1: run high-level (L2) optimizations and frequency calculations, 0: the low-level (L1) results are used |
| conformer_search | 0 | 1: perform conformational search, 0: do not. |
| rotor_scan | 0 | 1: perform 1D hindered rotor scans, 0: do not. |
| nrotation | 12 | Number of energy evaluations along a 1D hindered rotor scan. |
| me | 0 | 1: automatically run the master equation calculations, 0: do not. | 
| rotation_restart | 0 | Number of hindered internal rotor calculation restarts in case a lower energy point is found along a scan. |
| max_dihed | 5 | Maximum number of diherals for which exhaustive conformation search is done. |
| random_conf | 500 | Number of random conformers in case no exhaustive search is done. |

## Keywords Controlling the Quantum Chemical Calculations

| parameter  | default  | use  | description  |
|---|---|---|---|
| qc | gauss | Optional | The quantum chemistry package to use: available ones are gauss for Gaussian, NWChem and Q-Chem, but currently only Gaussian is supported. |
| methodclass | dft | NWChem | Class of methods used, other available values are mp2 or scf. Needed for the NWChem calculations. |
| gaussian_command | g09 | Gaussian | Command to run Gaussian. |
| method | b3lyp | Optional | Low-level (L1) method for reaction searches and conformational searches. | 
| basis | 6-31G | Optional | Low-level (L1) basis set for reaction searches and conformational searches. |
| high_level_method | M062X | Optional | High-level (L2) method for energy and frequency calculations. |
| high_level_basis | 6-311++G(d,p) | Optional | High-level (L2) basis set for energy and frequency calculations. |
| integral | - | Gaussian | Integral grid for Gaussian, which is only used for the high-level (L2) calculations. |
| irc_maxsteps | 30 | Optional | Maximum number of steps in IRC calculations. |
| irc_stepsize | 20 | Optional | Step size in IRC calculations in units of 0.01 Bohr. |

## Computational Environment
| parameter  | default  | use  | description  |
|---|---|---|---|
|queuing|pbs|Optional|pbs or slurm|
| scratch|/scratch/jzador|Optional|Scratch directory of the calculations|
|username| jzador| Required| User name of the user.|
|queue_name|medium|Required|Queue name of the calculations are submitted to.|
|slurm_feature| knl| Optional |What comes with -C in SLURM|
|ppn|1|Optional|Number of cores per quantum chemistry calculation, e.g., in Gaussian the number after %nprocshared.| 
|zf| 4| Optional |Number of characters in file numbers.|

## Parameters Controlling the Master Equation Calculations

| parameter  | default  | use  | description  |
|---|---|---|---|
|me_code| mess| Optional| Which ME code to use, mess or mesmer| 
|mess_command|mess|Optional|Command to run MESS.| 
| TemperatureList| 1000| Optional| See MESS manual.| 
|PressureList|760|Optional| See MESS manual.| 
| EnergyStepOverTemperature |.2| Optional| See MESS manual| 
|ExcessEnergyOverTemperature|30|Optional| See MESS manual.| 
| ModelEnergyLimit| 400| Optional| See MESS manual.| 
|CalculationMethod|direct|Optional| See MESS manual.| 
| ChemicalEigenvalueMax| 0.2 |Optional| See MESS manual.| 
|EnergyRelaxationFactor|200|Optional| See MESS manual.| 
|EnergyRelaxationPower| 0.85| Optional| See MESS manual.| 
|EnergyRelaxationExponentCutoff|12|Optional| See MESS manual.| 
|Epsilons | 7.08,310.387| Optional| See MESS manual.| 
|Sigmas|2.576,6.000|Optional| See MESS manual| 
| Masses| 4.0,87.0| Optional| See MESS manual| 
|mesmer_command|mesmer|Optional|Command to run MESMER|