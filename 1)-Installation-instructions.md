## Installing the executable ```cellsimgmx``` from GitHub

1. Clone the repository in a local directory: ```git clone https://github.com/matspunt/CellSimGMX.git```
2. By default, you should be on the main branch, with the latest stable code. If you want to make sure you are on this branch, run ```git checkout main```. If you want to install or work on the latest code, run ```git checkout development```
3. Use a virtual environment: ```python3 -m venv cellsimgmx``` OR **RECOMMENDED** ```conda create -n cellsimgmx```
4. Activate the venv: ```source cellsimgmx/bin/activate``` or ```conda activate cellsimgmx```
5. (conda env only). Install pip inside the conda environment: ```conda install pip```
6. (pip installation in a pip venv): simply run ```pip install .``` in the source directory (where setup.py is located)
7. **Recommended method** (pip installation in a conda venv): Make sure you are using the pip version that is local to your environment (check with ```which pip```). Run ```conda info --envs``` and explicitly hard link to the pip from that environment to prevent problems: ```/path/to/miniconda3/envs/cellsimgmx/bin/pip pip install .``` If your console scripts are not loaded (i.e. ```cellsimgmx``` is not recognized as command) add them to your ```~/.bashrc``` by running ```export PATH="~/.local/bin:$PATH"``` and ```source ~/.bashrc```
8. To overwrite an existing installation (for instance, because you made changes to the code and want to test them) run: ```pip install ../. –upgrade```. 
9. The package can now be called with ```cellsimgmx``` or ```python3 -m cellsimgmx```

## Modifying installation dependencies and adding to PyPi

There are two popular python packaging tools, ```pip``` and ```conda```. ```pip``` relies on a file called ```setup.py``` and includes the explicit dependencies as "install_requires". Note that these packages currently are not versioned, since the functions that are used from ```numpy``` etc are rather basic. For the final distribution of the package however, these should probably be explicitly versioned to ensure someone that install the package obtains the exact same Python environment as the developers used during testing. 

```pip``` can be used to install any arbitrary version of the code and is great for development since with one simple upgrade command, the latest version of the code can be directly tested. However, for adding the package as a non-source code install, both ```pip``` and ```conda``` demand explicit versioning of the code. This requires creating a tag and (arbitrary) version number. ```conda``` installation relies on a ```meta.yaml``` file which is annoying to work with for development. However, it can be very easily added when the code is in a production ready state. 

Note that the name of the executable (```cellsimgmx```) is absolutely arbitrary. The name of the executable is defined by two things. 1) The name of the main directory in the repo and 2) the install script in ```setup.py```. Should anyone want to change the name of the executable, you can replace all occurrences in ```setup.py``` of ```cellsimgmx``` by something else, and rename the main directory in the repo to something else. 
