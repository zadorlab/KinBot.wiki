# Input and Keywords

* [General Parameters](##general-parameters)
* [Reactant Information](#reactant-information)
* [Request Actions](#request-actions)
* [Conformational Search](#conformational-search)
* [Keywords Controlling the Quantum Chemical Calculations](#keywords-controlling-the-quantum-chemical-calculations)
* [Computational Environment](#computational-environment)
* [Parameters Controlling the Master Equation Calculations](#parameters-controlling-the-master-equation-calculations)


## Input
The main input is a json file (e.g. called input.json) in the directory where the calculations will be run.
The json dictionary lists the options and parameters of the KinBot run. When a default parameter value is defined, the keywords are optional. All keywords are case-sensitive. The username parameter needs to be specifically set for each user's .json file. 

json files can be validated e.g. with this online tool: https://jsonlint.com/.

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
"barrier_threshold" : 50.0,
"ppn" : 4,
"username" : "user",
"single_point_command" : "molpro -d /scratch/ --mpp -n 4",
"single_point_ppn" : 4,
"smiles" : "[CH2]CCCC"
}
```

## Restart
While KinBot is fully restartable, some parameters cannot be changed upon restart without compromising the calculations. These are marked with an asterisk (*). 

## General Parameters

| parameter  | default  | description  |
|---|---|---|
| `title`  | N/A  |  Title of the KinBot run. Required. |
| `verbose`  | 0  | Print verbose information to the log file  |

## Reactant Information

| parameter  | default   | description  |
|---|---|---|
|  `smiles` * | N/A  | [SMILES](https://en.wikipedia.org/wiki/Simplified_molecular-input_line-entry_system) of the starting well. Required if no structure is given.   |
| `structure` * | N/A  | Required if no smiles is given  | Structure of the starting well written in one vector in which each atom occupies four consecutive elements: the atom symbol followed by the x, the y and the z Cartesian coordinates of the atom.  |
| `charge` * | 0  | Charge of the PES. |
| `mult` * | N/A | Multiplicity of the PES. 1 is singlet, 2 is doublet, etc.  |
| `bimol` * | 0 | Whether or not the starting point is a bimolecular reaction. (under development)  |

## [Request Actions](https://github.com/zadorlab/KinBot/wiki/Request-Actions)

## [Conformational Search](https://github.com/zadorlab/KinBot/wiki/Conformational-Search)

## [Variable reaction coordinate transition state theory (VRC-TST) calculations](https://github.com/zadorlab/KinBot/wiki/Variable-reaction-coordinate-transition-state-theory-(VRC%E2%80%90TST)-calculations).

## [Reaction Types](https://github.com/zadorlab/KinBot/wiki/Reaction-Types)

         

## Keywords Controlling the Quantum Chemical Calculations

Note the three levels:
* L1: level for exploration
* L2 = high-level: level for good geometries and frequencies
* L3 = single-point : level for accurate electronic energies

Pro tip:
If you want to add additional keywords to your calculations, you can type them as part of the basis set. E.g., adding dispersion correction at the L2 level looks like `"high_level_basis": "6-311++G** EmpiricalDispersion=GD2"` in the `json` input file.

| parameter  | default  | description  | use with... |
|---|---|---|---|
| `qc` | `"gauss"` | The quantum chemistry package to use: available ones are 'gauss' for Gaussian, `"nwchem"` for NWChem and `"qchem"` for Q-Chem, but currently only Gaussian is supported. | |
| `methodclass` | `"dft"` |  Class of methods used, other available values are `"mp2"` or `"scf"`.  | NWChem |
| `qc_command` | `"g16"` | Command to run the quantum chemistry code. | all | 
| `method` | `"b3lyp"` |  Low-level (L1) method for reaction and conformational searches. | all |
| `basis` | `"6-31G"` | Low-level (L1) basis set for reaction and conformational searches. | all | 
| `barrierless_saddle_method` | `"b3lyp"` |  Low-level (L1) method for the `barrierless_saddle` family reaction and conformational searches. | all |
| `barrierless_saddle_basis` | `"6-31G"` | Low-level (L1) basis set for the `barrierless_saddle` family reaction and conformational searches. | all | 
| `calcall_ts` | `0` | `1`: Use CalcAll in the final optimization of saddle points at the L1 level. It is quite crucial in certain cases to use this setting. `0`: do not |
| `high_level_method` | `"M062X"` |  High-level (L2) method for energy and frequency calculations. | all | 
| `high_level_basis` | `"6-311++G(d,p)"` | High-level (L2) basis set for energy and frequency calculations. | all | 
| `barrierless_saddle_method_high` | `"b3lyp"` |  High-level (L2) basis set for energy and frequency calculations for the `barrierless_saddle` family. | all |
| `barrierless_saddle_basis_high` | `"6-31G"` | High-level (L2) basis set for energy and frequency calculations for the `barrierless_saddle` family. | all | 
| `integral` | `''` |  Integral grid, only used for the high-level (L2) calculations. | Gaussian |
| `opt` | `''` |  Convergence threshold in L2 calculations, as in `Opt=VeryTight`. | Gaussian |
| `irc_maxsteps` | `30` | Maximum number of steps in IRC calculations. | all |
| `irc_stepsize` | `20` | Step size in IRC calculations in units of 0.01 Bohr. | all |
| `L3_calc`| 0 | Turn on or off the generation of L3 input files and the reading of the L3 output files.| |
| `single_point_qc` | molpro | Code to use for single-point (L3) energies.
| `single_point_template` | `''` | If not specified, the default template is used. The user can specify a path to a modified file. An example is shown below this table. | `'all'` |
| `barrierless_saddle_single_point_template` | `''` | Molpro template for the `barrierless_saddle` family's L3 calculation. The user needs to provide this template, typically a CASPT2 calculation. | `'all'` |
| `barrierless_saddle_norbital` | `0` | Number of active orbitals for the L3 `barrierless_saddle` calculation. |  
| `barrierless_saddle_nelectron` | `0` | Number of electrons in the active orbitals for the L3 `barrierless_saddle` calculation. |  
| `barrierless_saddle_nstate` | `0` | Number of states for the L3 `barrierless_saddle` calculation. | 
| `single_point_command` | `''` | Command line string to run Molpro. User should always define this parameter if running single point calculations. If -n option for Molpro is used, the value (i.e. -n 4) should match the single_point_ppn value defined below. | Molpro |
| `single_point_key` | `''` | String to parse when searching for the energy in output. User should always define. | Molpro |
| `barrierless_saddle_single_point_key` | `''` | String to parse when searching for the energy in output for the L3 `barrierless_saddle` calculation. User should always define. | Molpro |


KinBot's internal Molpro template:
```
***,{name}
memory,1600,M
geomtyp=xyz
geometry={{
{natom}
{name}
{geom}
}}
{{uhf;wf,{nelectron},1,{spin},{charge}}}

basis=cc-pvdz-f12
rhf
CCSD(T)-F12

myena(1) = energy(1)
myenb(1) = energy(2)

basis=cc-pvtz-f12
rhf
CCSD(T)-F12

myenergy(2) = energy(1)
myenb(2) = energy(2)
---
 ```


## Computational Environment
| parameter  | default  | description  |
|---|---|---|
|`queuing`|`pbs`| 'pbs' or 'slurm' or 'fireworks' or 'local'|
| `scratch`|`''`|Scratch directory of the calculations|
|`username`|`''`| User name, required.|
|`queue_name`|`'medium'`|Queue name where the calculations are submitted to.|
|`queue_template`| `''` | The user can supply a queue submission script. The parameter is the name of the file. For details see below this table. When queuing is set to 'fireworks' a [Fireworks Queue Adapter .yaml file](https://materialsproject.github.io/fireworks/queue_tutorial.html) is expected.|
|`slurm_feature`| `''`| The SLURM feature defined after the -C, see [here](https://slurm.schedmd.com/sbatch.html).|
|`ppn`|1|Number of cores per quantum chemistry calculation, e.g., in Gaussian the number after %nprocshared.| 
| `single_point_ppn` | `4` | Number of cores to run the single-point calculations on. | all |
|`zf`| 4| Number of characters in file numbers.|
|`delete_intermediate_files`| `0`| Delete `chk`, `py` and `pbs` or `sbatch` files. Can be useful is disk space is limited. However, care must be taken. If for instance the `barrier_threshold` is increased, the deleted `chk` files will prevent the IRC calculations to proceed. Use this keyword wisely.|
|`queue_job_limit`| `-1` | If set to a positive number, no more than `queue_job_limit` jobs from user `username` are submitted to the queue. This counts jobs from other KinBot jobs or any other application from the user and it is checked every 30 seconds. In fireworks mode this is the number of jobs submitted to the queue at the beginning of the simulation. |
|`lpad_file`| `my_launchpad.yaml`| Only when using Fireworks. File with the necessary configuration to access the MongoDB server to manage FireWorks tasks. See examples below.|
|`fworker_file`| `my_fworker.yaml`| Only when using Fireworks. File with the necessary configuration to set up a worker carrying out the FireWorks tasks. See examples below.|

For the queuing system it is often necessary to include system-specific commands in the job submission script. Importantly, when using KinBot in a conda environment, one also has to modify the script to allow the activation and deactivation on the given nodes. To have maximum flexibility, KinBot allows the user to define her or his own script, which overwrites the default. The default template in KinBot for PBS is the following:

```
#! /bin/bash -f
#PBS -N {name}
#PBS -l nodes=1:ppn={ppn}
#PBS -q {queue_name}
#PBS -o {errdir}/$PBS_JOBNAME.stdout
#PBS -e {errdir}/$PBS_JOBNAME.err
#PBS -m n
```

while it is the following for SLURM:
```
#! /bin/bash -f

#SBATCH -N 1
#SBATCH -c {ppn}
#SBATCH -q {queue_name}
#SBATCH -o {errdir}/{name}.stdout
#SBATCH -e {errdir}/{name}.err
{slurm_feature}
```
When `queuing` is set to 'local', no jobs are submitted and KinBot just performs a 'dry run' evaluating data from already existing files. When it is set to 'fireworks', instead, KinBot expects a file called my_qadapter.yaml to be present in the execution directory if 'queue_template' is not specifed.  

The user can supply a file placed in the same directory as the input file, which will be used instead of the above defaults (see `queue_template` keyword). When providing custom templates, it is important to use these original templates and add the necessary lines to them, i.e., do not delete any of the original lines. If a certain line is creating some problems on the given system, it should be commented out rather than deleted. Useful to remember:
* A line beginning with # is a comment, while a line beginning with #PBS or #SBATCH is a directive.
* Substitutions can be used on other lines, but no additional substitutions are allowed. Everything else has to be hardwired. The substitution keys are:
  * {ppn} = 'ppn' keyword's value
  * {name} = name of the job, as generated by KinBot
  * {errdir} = the directory as determined by KinBot
  * {queue_name} = the 'queue_name' keyword's value
  * {slurm_feature} = the 'slurm_feature' keyword's value

Examples of Fireworks configuration files:
* `my_qadapter.yaml`
```
_fw_name: CommonAdapter
_fw_q_type: SLURM
rocket_launch: srun -n 8 rlaunch rapidfire --nlaunches infinite
nodes: 4
ntasks: 32
cpus_per_task: 1
ntasks_per_node: 8
walltime: '48:00:00'
qos: regular  
job_name: KB_FW

pre_rocket: "conda activate kinbot\nmodule load qchem"
post_rocket: null
```

* `my_launchpad.yaml`
```
authsource: KinBot
host: mongodb07
logdir: null
mongoclient_kwargs: {}
name: KinBot
password: *************
port: 27017
ssl: false
ssl_ca_certs: null
ssl_certfile: null
ssl_keyfile: null
ssl_pem_passphrase: null
strm_lvl: WARNING
uri_mode: false
user_indices: []
username: KinBot_admin
wf_user_indices: []
```

* `my_fworker.yaml`
```
name: CoriNode
category: ''
query: '{}'
```

## Parameters Controlling the Master Equation Calculations

| parameter  | default  | description  | use with... |
|---|---|---|---|
|`me_code`| mess| Name of the master equation code, `mess` for [MESS](http://tcg.cse.anl.gov/papr/codes/mess.html) and `mesmer` for [MESMER](https://www.chem.leeds.ac.uk/mesmer/introduction.html). | 
|`mess_command`|mess|Command to run MESS.| MESS |
|`TemperatureList`| 1000| See MESS manual.| MESS | 
|`PressureList`|760| See MESS manual.| MESS |MESS |
|`EnergyStepOverTemperature`|.2|  See MESS manual| MESS |
|`ExcessEnergyOverTemperature`|30| See MESS manual.| MESS |
|`ModelEnergyLimit`| 400|  See MESS manual.| MESS |
|`CalculationMethod`|direct| See MESS manual.| MESS |
|`ChemicalEigenvalueMax`| 0.2 |See MESS manual.| MESS |
|`EnergyRelaxationFactor`|200| See MESS manual.| MESS |
|`EnergyRelaxationPower`| 0.85| See MESS manual.| MESS |
|`EnergyRelaxationExponentCutoff`|15| See MESS manual.| MESS |
| `epsilon` | 0. | The epsilon parameter from the Lennard-Jones potential in units of `epsilon_unit`. | MESS |
| `epsilon_unit` | `K` | Unit of the epsilon in the Lennard-Jones potential. Can be `K`, `cm-1`, or `J/mol`.| MESS |
| `sigma` | 0. | The sigma parameter from the Lennard-Jones potential in Angstrom. |MESS |
| `collider` | `He` | The symbol for the collider, `He`, `N2`, `Ar`, `O2` or `H2O`. |MESS |
|`mesmer_command`|mesmer|Command to run MESMER| MESMER |

## Parameters Controlling the Uncertainty Analysis of Master Equation
| parameter  | default  | description  | use with... |
|---|---|---|---|
|`uq` |0 | Turns on (0)/ off (1) Uncertainty Analysis feature. |MESS |
|`uq_n` |100 |Number of MESS input files generated/number of iterations of MESS calculations |MESS |
|`uq_max_runs`|5|Maximum number of MESS calculations submitted to the queue at once|MESS| 
|`well_uq`|0.5|Uncertainty in stable intermediate  energy, +/- 0.5 kcal/mol|MESS|
|`barrier_uq`|1.0|Uncertainty in saddle point (TS) energy, +/- 1.0 kcal/mol|MESS| 
|`freq_uq`|1.2|Uncertainty harmonic positive frequencies, factor of 1.2 corresponds to values ranging from 0.833 to 1.2 times the original frequency. Scaling is exact for 100 1/cm, and is larger for smaller and smaller for larger frequencies. Same quantity is used for the hindered rotor uncertainties.|MESS|
|`imagfreq_uq`|1.1|Uncertainty in imaginary frequency, factor of 1.1 corresponds to values ranging from 0.909 to 1.1 times the original frequency.|MESS|
|`epsilon_uq`|1.2|Multiplicative uncertainty factor of the epsilon Lennard-Jones parameter.|MESS|
|`sigma_uq`|1.2|Multiplicative uncertainty factor of the sigma Lennard-Jones parameter.|MESS|
|`erelfact_uq`|1.2|Multiplicative uncertainty factor of the energy relaxation preexponential factor.|MESS|
|`enrelpow_uq`|1.2|Multiplicative uncertainty factor of the energy relaxation power.|MESS|
|`barrierless_rxn`|0|Whether or not you want to include barrierless channels in your MESS input file|MESS|
|`barrierless_template`|''|Name of the barrierless template file, which holds the barrierless block needed for MESS. See the `barrierless_mess.tpl` file in the `tpl` directory.|MESS|
|`barrierless_prod_template`|''|Name of the barrierless product template file, which holds the barrierless product block needed for MESS. See the `barrierless_prod_mess.tpl` file in the `tpl` directory.|MESS|
|`barrierless_energy`|0.|Energy of the barrierless step of the reaction.|MESS|
|`barrierless_states_file`|''|Name of the barrierless states file, which holds the state information for the barrierless step. See the `mc_flux.out` file in the `tpl` directory.|MESS|


