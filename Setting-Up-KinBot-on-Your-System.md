# Setting Up KinBot on Your System

## Prerequisites
KinBot is designed to run on high-performance computing resources.

The following software should be installed to run KinBot:
* Python >= 3.10
* A PBS or SLURM workload manager.
* At least one supported quantum chemistry backend (see below).

Additionally, KinBot depends on the following libraries. However, all of them are downloaded automatically when KinBot is installed via pip or conda, so there's no need for you to install them manually.
* numpy>=1.17.0
* ase>=3.19
* networkx
* rmsd
* sella

## Supported Quantum Chemistry Backends

| Backend | `qc` value | Notes |
|---|---|---|
| [Gaussian](http://gaussian.com/) | `"gauss"` | Tested with G09 and G16. `formchk` must be available on the head node. |
| [NWChem](https://nwchemgit.github.io/) | `"nwchem"` | |
| [Q-Chem](https://www.q-chem.com/) | `"qchem"` | |
| [ORCA](https://orcaforum.kofo.mpg.de/) | `"orca"` | Free for academic use. Sella optimizer is used automatically. |
| [FairChem](https://github.com/facebookresearch/fairchem) MLIP | `"fc"` | Machine-learned potential (UMA models). See setup instructions below. L1 only. |

### Setting up FairChem (UMA models)

Install the `fairchem-core` package and its dependencies into your Python environment:

```bash
pip install fairchem-core
```

If GPU support is needed, install PyTorch with the appropriate CUDA version first:
```bash
pip install torch --index-url https://download.pytorch.org/whl/cu121  # adjust cu121 to your CUDA version
pip install fairchem-core
```

Download a UMA model checkpoint to a permanent location on your cluster. The recommended starting model is `uma-s-1p2` (2.3 GB):

```bash
pip install huggingface_hub hf_xet
python -c "
from huggingface_hub import hf_hub_download
hf_hub_download(repo_id='facebook/UMA', filename='uma-s-1p2.pt', local_dir='/path/to/models/')
"
```

Available models:

| Model | Size | Notes |
|---|---|---|
| `uma-s-1p2.pt` | 2.3 GB | Recommended: best accuracy/speed tradeoff |
| `uma-s-1p1.pt` | 1.2 GB | Older small model |
| `uma-m-1p1.pt` | 11.2 GB | Higher accuracy, more memory required |

Verify the installation:
```bash
python -c "
from fairchem.core.units.mlip_unit import load_predict_unit
from fairchem.core import FAIRChemCalculator
calc = FAIRChemCalculator(load_predict_unit('/path/to/models/uma-s-1p2.pt', device='cuda'), task_name='omol')
print('OK')
"
```

Optionally:
* One of these master equation solvers to calculate rate coefficients
  * [MESS](http://tcg.cse.anl.gov/papr/codes/mess.html)
  * [MESMER](https://sourceforge.net/projects/mesmer/)
* [PESViewer](https://github.com/rubenvdvijver/PESViewer) to visualize the PES
* [Pybel](https://openbabel.org/docs/dev/UseTheLibrary/Python_Pybel.html), a Python wrapper of OpenBabel
* [RDKit including Python bindings](https://www.rdkit.org/docs/Overview.html)

## Installation
KinBot can be installed via `pip` or `conda`.
### PIP

    pip install kinbot
> **Note**
>  KinBot requires Python >= 3.10.

In order to run KinBot, please provide the path of a valid batch file for your SLURM/PBS scheduler via the `queue_template` keyword. The details of this and other keywoords can be consulted [here](https://github.com/zadorlab/KinBot/wiki/Input-and-Keywords#computational-environment).
