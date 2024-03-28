```CellSimGMX``` is a discrete element simulator for GROMACS, aimed especially at epithelial tissues. It can pack particles in predefined shapes on different surfaces, assemble these ‘cells’ into tissues and stack them on top of a matrix element if needed. In esence, it can be considered a supra coarse-grained method, modelling a single epithelial cell (tens of microns) as a couple hundred particles.

While setup of the necessary input files (coordinates and topologies) is happening in GROMACS formats (.itp/.top/.gro), this would allow conversion to other MD engines (e.g. LAMMPS, CHARMM). Especially as (currently) only simple harmonic bonds and Lennard-Jones potentials are used to parametrize the model, which are widely supported.

