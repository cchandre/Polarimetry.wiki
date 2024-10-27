## Requirements for Installing Packages
From a Terminal window 
 - Ensure you can run Python from the command line
```
python3 --version
```
 - Ensure you can run pip from the command line
```
python3 -m pip --version
```
For more information about these requirements, click [here](https://packaging.python.org/en/latest/tutorials/installing-packages/)

## Create a virtual environment  
To be done, once and for all:
```
python3 -m venv pypolar_env
```
## Installing PyPOLAR from PyPI. 
To be done for each installation and upgrade
```
source pypolar_env/bin/activate
python3 -m pip install "Polarimetry"
```
For installing a specific version:
```
source pypolar_env/bin/activate
python3 -m pip install "Polarimetry==XXX"
```
where XXX is the version number, e.g., 2.6.4

## Run PyPOLAR  
To be done each time you want to run PyPOLAR
```
source pypolar_env/bin/activate

python3 -c """
from polarimetry import PyPOLAR
PyPOLAR.main()
"""
```
