## Basic usage instructions

Running ```cellsimgmx -h``` will output:

```
CellSimGMX: A 3D discrete element framework simulator for epithelial tissues using GROMACS

-h, --help            show this help message and exit
--ff-dir FF_DIR, -ff FF_DIR
                    Path to the directory where the forcefield is stored (accepts arbitrary .itp file names)
--input-dir INPUT_DIR, -in INPUT_DIR
                    Path to the directory where the simulation input is stored (accepts arbitrary .json file name)
--output-dir OUTPUT_DIR, -out OUTPUT_DIR
                    Path where files should be generated and simulation should be run
--no-sim, -nosim      Does not run a simulation, but does generate all input files like a dryrun.
--verbose, -v         Optional argument. When enabled, prints detailed logging. Useful for debugging output.
```

The programme doesn't have too many options right now. One needs to explicitly link to the _directory_ (not a file!) where the force field and input file are located (two separate flags ```--input-dir``` and ```-ff-dir```) and specify an output directory ```--output-dir```. In principle relative paths work for these commands, but I recommend always feeding them in as absolute paths. For instance:

```
cellsimgmx --ff-dir /wrk/matspunt/coding/gmx_CellModel/cellsimgmx/ff --input-dir /wrk/matspunt/coding/gmx_CellModel/cellsim
gmx/ff --output-dir /wrk/matspunt/coding/gmx_CellModel/cellsimgmx/output
```

It is recommended to execute the command _inside_ the output directory in a terminal such that the program log is also saved in that directory. 

One can test the coordinate and topology creation modules by adding the flag ```--no-sim```. This will run everything up until the stage of the GROMACS simulations

## Modifying the input

The programme takes as input two files. A GROMACS compatible forcefield.itp (similar to the Martini definition of particles, minus electrostatics) and a custom input file in the JSON format.

### Forcefield 

The code supports parsing of:

**1)** [atomtypes] directive and an arbitrary number of atoms. name, mass, sigma, epsilon are all saved internally to write the appropiate molecule.itp. 

**2)** [nonbond_params] directive for an arbitrary number of cross interactions between particle names. Of course, particle names should match those in the [atomtypes] directive. 

**3)** [bondtypes] directive. An arbitrary number of bonds can be added. The programme does not care about the actual parameters you use, you can use all values and bonded types. It simply takes the input as given and does _NO EXPLICIT ERROR CHECKING_. One needs to be especially careful about mistakes in the force field --> these are always propagated in the resulting simulation. 

About [pairtypes] directive. Potentially later in the parameterization one would like to add additional L-J interactions (as is done in the GROMOS family of force fields). This can be very easily added as the ```ForcefieldParser``` class is highly modular. 

### input.JSON

(Note that this file can have an arbitrary name, as long as it has the *.JSON extension. The programme simply searches for any *JSON files in the given ```--input-dir``` flag)

The JSON format is a fixed file format with defined indentation and well-supported by integrative IDE's such as VS Code (so that any mistakes are always highlighted). Any mistakes in the JSON format will lead to decoding errors by the ```json``` package in Python. The choice for JSON is mainly that it allows explicit inclusion of descriptions, which explain what the option controls for quick referencing. 

The JSON file is formatted in five classes, which intuitively map on to the code structure. ```Cell``` controls the aspects of a single cell in the system. ```Layer``` (currently unused) would control the definition of multiple cell layers. ```Tissue``` controls the final resulting tissue, composed of Layers and Cells while ```Matrix``` (assuming it is enabled in that specific simulation) separately controls the definition of the desired Matrix. ```Simulation``` then takes the internal class ```System``` in the Python code and applies the GROMACS inputs to them as defined in the JSON. ```Simulation``` thus solely affects GROMACS settings. 

**NOTE** arbitrary categories and options can be added to the JSON. The code simply parses _everything_ in the JSON and saves the parameters in a verbose way. For instance, ```nr_of_particles``` in the JSON becomes ```nr_of_particles``` in the code. Thus, whatever name is supplied in the JSON, is exactly the name as used internally in the code. 

The code does a little bit of input checking for egregious inputs, but in principle many, many input combinations are allowed that are impossible (for instance, packing 1000 particles on a small radius to construct a cell won't ever be resolved and will lead to timeouts that won't be caught. This can lead to the code running endlessly). The focus has not been on catching such exceptions, since this is a lot of work. Keep that in mind!
