# Setting Up KinBot on Your System

## Prerequisites
KinBot is designed to run on high-performance computing resources. 

The following software should be installed to run KinBot:
* Python >=3.8
* [Pybel](https://openbabel.org/docs/dev/UseTheLibrary/PythonInstall.html), a Python distribution of OpenBabel 
* [RDKit including Python bindings](https://www.rdkit.org/docs/Install.html) 
* A PBS or SLURM workload manager
* [Gaussian](http://gaussian.com/). We have tested KinBot with G09 revision D01 (note that besides Gaussian on the compute nodes its `formchk` utility needs to be available on the head node where KinBot is running). We are currently working on NWChem and QChem to be available with KinBot.
* ~~[Our fork](http://github.com/zadorlab/ase) of [ASE](https://wiki.fysik.dtu.dk/ase/).~~ [ASE](https://wiki.fysik.dtu.dk/ase/).

Optionally:
* One of these master equation solvers to calculate rate coefficients
  * [MESS](http://tcg.cse.anl.gov/papr/codes/mess.html) 
  * [MESMER](https://sourceforge.net/projects/mesmer/) 
* [PESViewer](https://github.com/rubenvdvijver/PESViewer) to visualize the PES

**Important**: Pybel, RDKit and ASE need to be in the Python path.

## Installation 
Download the code from https://github.com/zadorlab/KinBot and run the setup.py file:
```
python setup.py build
python setup.py install
```

Alternatively, you can also install the latest stable version (which might be slightly behind compared to what is on GitHub) using conda, the below example is for Python 2.7 (we are working on Python 3.6 compatibility):

```
conda install -c zadorlab ase python=2.7
conda install -c rdkit -c openbabel -c zadorlab kinbot python=2.7
conda install -c pacchem mess python=2.7
```
It is advised to install this into a dedicated environment. Also, please modify the `queue_template` keyword and add a custom file to activate the conda environment when the jobs are submitted to the queue. More information about this is [here](https://github.com/zadorlab/KinBot/wiki/Input-and-Keywords#computational-environment).
