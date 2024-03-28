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

The programme doesn't have too many options right now. One needs to explicitly link to the _directory_ where the force field and input file are located (two separate flags ```--input-dir``` and ```-ff-dir```) and specify an output directory ```--output-dir```. In principle relative paths work for these commands, but I recommend always feeding them in as absolute paths. 

```
cellsimgmx --ff-dir /wrk/matspunt/coding/gmx_CellModel/cellsimgmx/ff --input-dir /wrk/matspunt/coding/gmx_CellModel/cellsim
gmx/ff --output-dir /wrk/matspunt/coding/gmx_CellModel/cellsimgmx/output
```

One can test the coordinate and topology creation modules by adding the flag ```--no-sim```. This will run everything up until the stage of the GROMACS simulations