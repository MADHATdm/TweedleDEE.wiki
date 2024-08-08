In addition to the Fermi-LAT photon and spacecraft files (SEE section on generating these files here), the user must specify a config.yaml file. If the user is interested in running for dwarf galaxies, the user can download the defaultsYEAR.yaml located [here](https://github.com/fermiPy/dmsky/blob/master/dmsky/data/targets/dwarfs). Lastly, the user needs the source catalog downloaded in the same directory as the tweedleDEE.py file (this can be done automatically if the user has pip installed requests and runs configure_input_files(), see below). 

The user should then run python3 tweedleDEE.py to setup the initial files and directories. This process downloads the source catalog, sets up the intial directories, and can generate a config.yaml file for each dwarf if using the defaultsYEAR.yaml. Note: There is a bool as the second argument to configure_input_files() where the user can decide to include gathering the IDs.tsv and Exposures.tsv for the list of dwarfs updated with MADHATv2.


Once the initial config.yaml files have been configured, the user can run the python3 tweedleDEE.py with (section uncommented) to create the background model and PMFs for the location(s) of interest. Note: Creating the background can take multiple hours to complete (If running for multiple locations, see the section on parallelization).


Note: After the background has been created, the tweedleDEE will run the functions () which create files needed for the PMF to be created (these are the IDs.tsv and Exposures.tsv if using dwarfs. Otherwise it will automatically create an ID and Exposure for the location of interest). 
