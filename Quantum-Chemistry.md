[Back to Input](https://github.com/zadorlab/KinBot/wiki/Input-and-Keywords)

Note the three levels:
* L1: level for exploration
* L2 = high-level: level for good geometries and frequencies
* L3 = single-point : level for accurate electronic energies

Pro tip:
If you want to add additional keywords to your calculations, you can type them as part of the basis set. E.g., adding dispersion correction at the L2 level looks like `"high_level_basis": "6-311++G** EmpiricalDispersion=GD2"` in the `json` input file.

| parameter  | default  | description  | use with... |
|---|---|---|---|
| `qc` | `"gauss"` | The quantum chemistry package to use: `"gauss"` (Gaussian), `"nwchem"` (NWChem), `"qchem"` (Q-Chem), `"orca"` (ORCA), `"fc"` (FairChem MLIP). | |
| `methodclass` | `"dft"` |  Class of methods used, other available values are `"mp2"` or `"scf"`.  | NWChem |
| `qc_command` | `"g16"` | Command to run the quantum chemistry code. For ORCA, set to the full path of the ORCA executable. Not used for `fc`. | all except `fc` |
| `method` | `"b3lyp"` |  Low-level (L1) method for reaction and conformational searches. | all except `fc` |
| `basis` | `"6-31G"` | Low-level (L1) basis set for reaction and conformational searches. | all except `fc` |
| `barrierless_saddle_method` | `"b3lyp"` |  Low-level (L1) method for the `barrierless_saddle` family reaction and conformational searches. | all except `fc` |
| `barrierless_saddle_basis` | `"6-31G"` | Low-level (L1) basis set for the `barrierless_saddle` family reaction and conformational searches. | all except `fc` |
| `calcall_ts` | `1` | `1`: Use CalcAll in the final optimization of saddle points at the L1 level. For Gaussian this sets the CalcAll keyword; for ORCA and `fc` it sets `gamma=0.0` in Sella. `0`: do not. | all |
| `high_level_method` | `"M062X"` |  High-level (L2) method for energy and frequency calculations. Not used for `fc` (which runs at L1 only). | all except `fc` |
| `high_level_basis` | `"6-311++G(d,p)"` | High-level (L2) basis set for energy and frequency calculations. | all except `fc` |
| `barrierless_saddle_method_high` | `"b3lyp"` |  High-level (L2) method for energy and frequency calculations for the `barrierless_saddle` family. | all except `fc` |
| `barrierless_saddle_basis_high` | `"6-31G"` | High-level (L2) basis set for energy and frequency calculations for the `barrierless_saddle` family. | all except `fc` |
| `integral` | `''` |  Integral grid, only used for the high-level (L2) calculations. | Gaussian |
| `opt` | `''` |  Convergence threshold in L2 calculations, as in `Opt=VeryTight`. | Gaussian |
| `guessmix` | `0` | `1`: use `Guess=(Mix,Always)` in Gaussian to break spatial symmetry. | Gaussian |
| `irc_maxpoints` | `30` | Maximum number of steps in IRC calculations. | all |
| `irc_stepsize` | `20` | Step size in IRC calculations in units of 0.01 Bohr. | all |
| `irc_maxcycle` | `999` | Maximum number of iterations to converge each point along the IRC path (`IRC(MaxCycle=n)`). | Gaussian |
| `use_sella` | `false` | Use the [Sella](https://github.com/zadorlab/sella) optimizer. Automatically enabled for `orca` and `fc`. | all |
| `sella_kwargs` | `{}` | Dictionary of keyword arguments passed to Sella, e.g. `{"internal": true}`. `internal` and `gamma` are set automatically when needed. | `use_sella`, `orca`, `fc` |
| `sella_fmax` | `0.005` | Maximum force (eV/Å) for Sella convergence. | `use_sella`, `orca`, `fc` |
| `sella_steps` | `250` | Maximum number of Sella optimization steps. | `use_sella`, `orca`, `fc` |
| `calc_kwargs` | `{}` | Additional keyword arguments merged into the calculator setup. | all |
| `imagfreq_threshold` | `50.0` | Threshold (cm⁻¹) below which spurious imaginary frequencies are accepted for floppy structures. | all |
| `orcablocks` | `''` | Additional ORCA block input appended to the input file, e.g. `"%scf MaxIter 300 end"`. The `%pal nprocs` block is set automatically from `ppn`. | ORCA |
| `orcasimpleinput` | `''` | Additional keywords appended to the ORCA simple input line (after method and basis). | ORCA |
| `nn_model` | `null` | Path to the NN PES model file. | `nn_pes` |
| `fc_model_path` | `''` | **Required when `qc = "fc"`**. Absolute path to the local FairChem checkpoint file, e.g. `"/scratch/models/uma-s-1p2.pt"`. | `fc` |
| `fc_task_name` | `"omol"` | FairChem task name. Options: `"omol"` (gas-phase molecules, default), `"omat"` (bulk inorganic), `"oc20"` (heterogeneous catalysis), `"oc22"`, `"odac"`, `"omc"`. | `fc` |
| `fc_device` | `"cpu"` | Device for FairChem inference: `"cpu"`, `"cuda"`, `"cuda:0"`, etc. Use `"cuda"` for GPU-accelerated runs. | `fc` |
| `L3_calc`| `0` | Turn on or off the generation of L3 input files and the reading of the L3 output files.| |
| `single_point_qc` | `"molpro"` | Code to use for single-point (L3) energies. | |
| `single_point_template` | `''` | If not specified, the default template is used. The user can specify a path to a modified file. An example is shown below this table. | all |
| `barrierless_saddle_single_point_template` | `''` | Molpro template for the `barrierless_saddle` family's L3 calculation. The user needs to provide this template, typically a CASPT2 calculation. | all |
| `barrierless_saddle_norbital` | `0` | Number of active orbitals for the L3 `barrierless_saddle` calculation. |
| `barrierless_saddle_nelectron` | `0` | Number of electrons in the active orbitals for the L3 `barrierless_saddle` calculation. |
| `barrierless_saddle_nstate` | `0` | Number of states for the L3 `barrierless_saddle` calculation. |
| `single_point_command` | `''` | Command line string to run Molpro. User should always define this parameter if running single point calculations. If -n option for Molpro is used, the value (i.e. -n 4) should match the single_point_ppn value defined below. | Molpro |
| `single_point_key` | `''` | String to parse when searching for the energy in output. User should always define. | Molpro |
| `barrierless_saddle_single_point_key` | `''` | String to parse when searching for the energy in output for the L3 `barrierless_saddle` calculation. User should always define. | Molpro |

## FairChem MLIP (qc = "fc")

[FairChem](https://github.com/facebookresearch/fairchem) provides machine-learned interatomic potentials (MLIPs) trained on large DFT datasets. When `qc = "fc"`, KinBot uses the [UMA](https://huggingface.co/facebook/UMA) models via `FAIRChemCalculator`.

**Important notes:**
- FairChem runs at L1 only. High-level (L2) DFT refinement is not performed automatically. If L2 is desired, run KinBot a second time with a DFT backend using the L1 geometries as starting points.
- `method`, `basis`, and `qc_command` are ignored.
- Sella is always used as the optimizer (set automatically).
- Charge and spin multiplicity are passed to the calculator via `mol.info`.

**Recommended model:** `uma-s-1p2` (best accuracy/speed tradeoff for gas-phase molecules). Download from [HuggingFace](https://huggingface.co/facebook/UMA):

```bash
pip install huggingface_hub hf_xet
python -c "
from huggingface_hub import hf_hub_download
hf_hub_download(repo_id='facebook/UMA', filename='uma-s-1p2.pt', local_dir='/path/to/models/')
"
```

**Example input:**
```json
{
  "qc": "fc",
  "fc_model_path": "/path/to/models/uma-s-1p2.pt",
  "fc_task_name": "omol",
  "fc_device": "cuda",
  "sella_fmax": 0.05,
  "reaction_search": 1,
  "conformer_search": 1,
  "rotor_scan": 1
}
```

## ORCA (qc = "orca")

[ORCA](https://orcaforum.kofo.mpg.de/) is a free quantum chemistry package. When `qc = "orca"`, Sella is used as the optimizer (set automatically). Both L1 and L2 calculations are supported.

**Example input:**
```json
{
  "qc": "orca",
  "qc_command": "/path/to/orca",
  "method": "PBE",
  "basis": "def2-SVP",
  "high_level_method": "DLPNO-CCSD(T)",
  "high_level_basis": "def2-TZVP",
  "orcablocks": "%scf MaxIter 300 end",
  "high_level": 1
}
```

While KinBot is fully restartable, some parameters cannot be changed upon restart without compromising the calculations. These are marked with an asterisk (*). 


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