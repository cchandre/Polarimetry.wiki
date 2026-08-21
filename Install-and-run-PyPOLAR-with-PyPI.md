# Install and Run PyPOLAR with PyPI

## Requirements for installing packages

 - Ensure you can run Python from the command line

Open a Terminal window (or a PowerShell on Windows) and run the following command:
```bash
python3 --version
```
If Python is not installed on your computer or if the version is lower than 3.8, please install or upgrade to a new version of Python. For a complete guide on how to do it, click [here](https://realpython.com/installing-python/)

 - Ensure you can run pip from the command line
```bash
python3 -m pip --version
```

For more information about these requirements, click [here](https://packaging.python.org/en/latest/tutorials/installing-packages/)

## Create a Python virtual environment  

Run the following command once and for all on the computer where you want you to install PyPOLAR:
```bash
python3 -m venv pypolar_env
```
Once `pypolar_env` created, it serves as the virtual environment where PyPOLAR will be able to run. If you want to know more about Python virtual environments, click [here](https://realpython.com/python-virtual-environments-a-primer/). For a summary with the main steps, click [here](https://github.com/cchandre/Polarimetry/wiki/Python-Virtual-Environment-Primer).

## Installing PyPOLAR from PyPI

Run the following command for each installation and upgrade of PyPOLAR:
```bash
source pypolar_env/bin/activate
python3 -m pip install polarimetry
```
For installing a specific version:
```bash
source pypolar_env/bin/activate
python3 -m pip install polarimetry==XXX
```
where XXX is the version number, e.g., 2.6.4

## Run PyPOLAR  

Run the following command each time you want to use PyPOLAR
```bash
source pypolar_env/bin/activate
pypolar
```
>[!NOTE]
>Linux Font Rendering: On some Linux distributions, you may experience font rendering issues, such as blurry text or incorrect sizing. This is due to Tkinter's limited compatibility with modern Wayland display servers and high-DPI fractional scaling. If you experience severe blurriness, forcing your desktop environment to use an X11 session may improve the appearance. 