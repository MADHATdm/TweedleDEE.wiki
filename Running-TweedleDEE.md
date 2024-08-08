This is a list of the required files needed to generate PMF files in tweedleDEE.py:
- Fermi-LAT photon files
- Fermi-LAT spacecraft file
- gll_psc_vXX.fit (4FGL-DR4 source catalog)
- config.yaml
- IDs_updated.tsv
- Exposures.tsv

For downloading the Fermi-LAT photon and spacecraft data files, see the Wiki page [Fermi‐LAT Data Queries](https://github.com/MADHATdm/TweedleDEE/wiki/Fermi%E2%80%90LAT-Data-Queries)

The 4FGL-DR4 source catalog (as well as the IDs_updated.tsv and Exposures_updated.tsv if you are interested in maintaining the ID numbers from MADHATv2) can be automatically downloaded. You will need to look in the main() function of tweedleDEE.py, and specify the input parameters of the function configure_input_files(). A snippet is displayed below:

The first argument is string that allows you to select which catalog to use (testing of tweedleDEE was using gll_psc_v32.fit. See the [source catalog](https://fermi.gsfc.nasa.gov/ssc/data/access/lat/14yr_catalog/) page for the most up-to-date catalog). The second argument is a bool, which when set to True, will download the IDs_updated.tsv and Exposures_updated.tsv files. If you are running for a single dwarf (or a single location in the sky) and do not want these ID files, you can set the bool to False. These files will be created with new ID number for that dwarf or sky location.

There is a template config.yaml file located in the config directory. This file is used to set the parameters for FermiPy's runGTAnalysis() function. If the user is interested in running for dwarf galaxies, the user can download the [defaultsYEAR.yaml](https://github.com/fermiPy/dmsky/blob/master/dmsky/data/targets/dwarfs) into the config directory. Once you have your sky location's photon and spacecraft data downloaded in the proper directories, and you have set the parameters in the configure_input_files() function, you can run the command:

python3 tweedleDEE.py

in the terminal. This will download the selected files into the proper directories, as well as create copies of the template config.yaml files (for each sky location/dwarf) with the proper coordinates filled out in the directory of the location/dwarf.

You can then comment out the configure_input_files() line, and uncomment the sections used to create the background model and PMFs for the location(s) of interest.

Note: Creating the background can take multiple hours to complete (If running for multiple locations, see the section on parallelization).
Note: After the background has been created, the tweedleDEE will run the functions (update_exposures() and update_IDs()) which create files needed for the PMF to be created (these are the IDs.tsv and Exposures.tsv if using dwarfs. Otherwise it will automatically create an ID and Exposure for the location of interest). 

### Running multiple locations in parallel:
This section of the code is still underwork (for optimization), but you can uncomment the section in the code and select the number of cores that your computer will be using (max_workers=cpu_cores). 