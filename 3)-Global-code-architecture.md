## Global overview Python code

For those not too familiar with architectures of Python programmes, I will quickly summarize the main Python files and what their aim is. 

**1)**```__init.py```. This file allows you to import classes in your programme internally. Meaning that you don't have to _explicitly_ link to the Python file on disk where a class resides, but you can simply write ```import SomeClass```. Any new class that is written, should be added to this file so that it can be easily imported in other ```.py``` files. 

**2)** ```main.py```. This is the main run script for the programme. Here, ```logging``` is initiated. The default Python logging module is quite convenient as one can create a central log of the programme with details about the execution (written as ```cellsimgmx-{timestamp}.log```). 

Logging comes in three flavours ```INFO```, ```WARNING``` and ```ERROR``` which should be self-explanatory. ```ERRORS``` will always lead to a ```sys.exit(1)``` and prematurely end the programme. **NOTE**: the programme log file is currently saved in the directory where the command to run the programme is _executed_ and not in the given ```--output-dir```. I am not so sure how to change this. A workaround is to always execute the ```cellsimgmx``` command _inside_ the output directory. 

In ```main.py```, the modules of the code that need to be executed are called. Not all classes used will be in here, because some classes depend on other classes and execute them in a dependent manner. 

**3)** ```settings_parser.py```. This is the first real code that is executed. This file includes modules that parse the 1) input flags on the command line, 2) parse the input.JSON file and save the parameters in a dictionary, 3) parse the forcefield.itp and save the parameters internally in a dictionary. All of this input is then inherited by all _other_ classes by simply writing ```self.cli_parser = CLIParser()``` or ```self.json_parser = JSONParser()``` or ```self.ff_parser = ForcefieldParserGMX()``` as a member of that class.

**4)** ```cell.py``` includes the next set of classes that are always executed. Constructs the coordinates and .itp for a single cell. 

**5)** ```tissue.py``` then multiplies the individually built cell into a tissue of the desired packing and number of cells. If a matrix is requested, it will add the matrix. The final class ```SystemConstructor``` then creates an object ```System``` which includes the final system coordinates and topology information. This can include a single cell only, a single cell on matrix, a tissue, a tissue on matrix etc. But ```SYSTEM-timestamp.gro``` contains the coordinates of the requested system. 

**6)** ```gromacs.py``` takes the ```System``` object, writes .mdp files and executes the simulations. The JSON option in Simulation ```ensemble``` sets the equilibration routine. ```NVE``` does NVE equilibration, and NVE production. ```NVT``` does NVE equilibration, NVT equilibration and NVT production while ```NpT``` does NVE equilibration, NVT equilibration, NpT equilibration and NpT production. Minimization is always performed and can be configured with steepest descent (```minimization``` set to```steep```) or conjugate descent (set to ```cg```). Some systems fail later with steepest descent and so I generally use ```cg``` since it's only marginally more expensive. 

## Files written by the programme

Various outputs are generated. The log (```cellsimgmx-timestamp.log```) was already mentioned. In general, all important files are timestamped. The following tree structure is representative of a ```cellsimgmx``` run:

```
├── CELL-09-28-09.gro
├── cellsimgmx-09-28.log
├── em
│   ├── em.edr
│   ├── em.gro
│   ├── em.log
│   ├── em.tpr
│   └── em.trr
├── mdps
│   ├── em.mdp
│   ├── NVE_eq.mdp
│   ├── NVT_eq.mdp
│   └── production.mdp
├── NVE_eq
│   ├── NVE_eq.cpt
│   ├── NVE_eq.edr
│   ├── NVE_eq.gro
│   ├── NVE_eq.log
│   ├── NVE_eq.tpr
│   └── NVE_eq.xtc
├── NVT_eq
│   ├── NVT_eq.cpt
│   ├── NVT_eq.edr
│   ├── NVT_eq.gro
│   ├── NVT_eq.log
│   ├── NVT_eq.tpr
│   └── NVT_eq.xtc
├── prod
│   ├── prod.cpt
│   ├── prod.edr
│   ├── prod.gro
│   ├── prod.log
│   ├── prod.tpr
│   └── prod.xtc
├── SYSTEM-09-28-09.gro
├── system.top
└── toppar
    ├── CELL-09-28-09.itp
    └── forcefield.itp
```
The first files that are written are ```CELL-timestamp.gro``` and ```toppar/CELL-timestamp.itp```. These are always written. Then, based on the desired inputs (tissue, matrix etc) ```SYSTEM-timestamp.gro``` contains the coordinates used in the GROMACS simulations. Since all cells in the current iteration are homogeneous (that is, identical copies of each other), ```system.top``` simply defines the number of cells as ```CELL <int>``` and only a single CELL topology is required. Obviously, for different CELLs this will have to be changed. If a matrix is defined, it will be written separately as ```MX-timestamp.itp```. 

MDP files are saved dynamically in ```mdps``` and inputs are _hardcoded_ in ```gromacs.py```. This has the advantage that the same run settings will consistently be used for all simulations, but has customizability as disadvantage. In principle, each mdp setting can easily be exposed to ```input.JSON``` (as has been done with the timestep and minimization options). However, I have not yet done this to promote readability. It is quite easy though and one can take the timestep as an example for how to implement this. 

GROMACS simulations are executed as ```<dir_name>``` belonging to the stage of the simulation. The ensemble in ```prod``` is defined by the ```ensemble``` option in the JSON as explained above. 

With the ```--no-sim``` flag, GROMACS wouldn't be called and these directories wouldn't be saved. 
