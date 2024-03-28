## settings_parser.py

### CLIParser

This class solely wraps the ```argparse``` functionality and exposes the program command flags to the internal code structure. New command line options can easily be added. See: https://www.cherryservers.com/blog/how-to-use-python-argparse

### JSONParser

Does a few checks whether an ```input.JSON``` file can be found in ```--input-dir```. Saves the ```input.JSON``` options an internal dictionary. This class is rather verbose but in ```def extract_json_values()``` some checking of input values is done. To access the JSON options on different classes, ```import JSONParser``` and in ```def __init__``` run ```self.json_parser = JSONParser()```. Values can then be obtained by running ```json_values = self.json_parser.json_values```. For instance, the option: ```box_coord_offset = json_values["box_coord_offset"]``` can be accessed like this. 

### ForceFieldParserGMX

Does a few checks whether a forcefield can be found in ```-ff-dir```. Then extracts the force field information in dictionaries (```self.atomtypes```, ```self.nonbond_params``` and ```self.bondtypes```). To access these dictionaries in other classes of the code, simply run ```import ForceFieldParserGMX``` and ```self.ff_parser = ForcefieldParserGMX()```. Then one can for instance access the masses by running ```mass = self.ff_parser.atomtypes[atomname]['mass']``` etc. 


## cell.py

### CellConstructor

This class creates the internal object of a ```Cell``` (particle coordinates only!). First, the ```Cell``` object is populated by packing the desired number of particles on sphere given by ```cell_radius``` using the Golden spiral method. I experimented with various initial packing shapes, but currently only a pure sphere is supported. An image of the final object is saved when the ```--verbose``` flag is enabled. The final particle coordinates are saved in ```self.particles```. 

### CellTopology

Takes the list ```self.particles``` and assigns atomnames to the coordinates based on the input settings which are saved as ```self.atomnames```. This allows a combination of particle names and particle distributions. Then, if surface bonds are enabled (```nearest_neighbour_springs```), nearest neighbours are localized and bonds are drawn between them. A coordinate (.gro) file of a single cell is saved as ```CELL-{timestamp}.gro```. And ```CELL-{timestamp}.itp``` is saved, which selectively checks whether nearest neighbour bonds are enabled. 

## tissue.py

### TissueConstructor

Checks whether a ```Tissue``` simulation was enabled (maybe you just want to simulate a single cell). Then finds the particle names and coordinates, and based on the ```self.cell_gro_content``` names+coords packs the tissue in various ways (split over different functions). 

### MatrixConstructor

First checks whether ```Matrix``` is set to on or off in the JSON (```matrix_on_off```). If it is enabled, continues the class and then builds a matrix based on a single cell or tissue and the subsequent topology. The result of this class is ```self.system_coords``` which includes the final atom names and system coordinates. 

### SystemConstructor

Does a bit of processing on the final coordinates. Fits a box around the coordinates (one can define the vacuum offset in the JSON using: ```box_coord_offset```, if set to 0 the box would be fully periodic in x, y and z). Writes the ```SYSTEM-{timestamp}.gro``` and centers the coordinates. At the level of the code, centering can be disabled by setting ```centering = True``` to False (on line 567). Then, based on the final system (cell, tissue, cell+matrix, tissue+matrix etc)