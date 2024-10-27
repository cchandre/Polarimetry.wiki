## Requirements for Installing Packages
 - Ensure you can run Python from the command line
```
python3 --version
```
 - Ensure you can run pip from the command line
```
python3 -m pip --version
```
 - Create a virtual environment
```
python3 -m venv pypolar_env
source pypolar_env/bin/activate
```

## Installing PyPOLAR from PyPI
```
python3 -m pip install "Polarimetry"
```

## Run PyPOLAR
```
python -c """
from polarimetry import PyPOLAR
PyPOLAR.main()
"""

```
