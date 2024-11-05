This is a list of the required files needed to generate PMF files in tweedleDEE.py:
- Fermi-LAT photon files
- Fermi-LAT spacecraft file
- gll_psc_vXX.fit (4FGL-DR4 source catalog)
- config.yaml
- IDs_updated.tsv
- Exposures.tsv

For downloading the Fermi-LAT photon and spacecraft data files, see the Wiki page [Fermi‐LAT Data Queries](https://github.com/MADHATdm/TweedleDEE/wiki/Fermi%E2%80%90LAT-Data-Queries)

The 4FGL-DR4 source catalog (as well as the IDs_updated.tsv and Exposures_updated.tsv if you are interested in maintaining the ID numbers from MADHATv2) can be automatically downloaded. You will need to look in the main() function of tweedleDEE.py, and specify the input parameters of the function configure_input_files(). A snippet is displayed below:

The first argument is string that allows you to select which catalog to use (testing of tweedleDEE was using gll_psc_v32.fit. See the [source catalog](https://fermi.gsfc.nasa.gov/ssc/data/access/lat/14yr_catalog/) page for the most up-to-date catalog). The second argument is a bool, which when set to True, assumes you are using the [defaultsYEAR.yaml](https://github.com/fermiPy/dmsky/blob/master/dmsky/data/targets/dwarfs) file for known dwarf galaxies (This should be downloaded into the config directory*). If you are running for a single dwarf (or a single location in the sky) and do not want these ID files, you can set the bool to False. These files will be created with new ID number for that dwarf or sky location.

There is a template config.yaml file located in the config directory (for more information on how to setup the config.yaml file, look at the [FermiPy documentation](https://media.readthedocs.org/pdf/fermipy/latest/fermipy.pdf)). This file is used to set the parameters for FermiPy's runGTAnalysis() function. Once you have your sky location's photon and spacecraft data downloaded in the proper directories, and you have set the parameters in the configure_input_files() function, you can run the command: `python3 tweedleDEE.py`in the terminal. This will download the selected files into the proper directories. It also combines the names of the photon files into an events.txt file to be used by runGTAnalysis(). If you are using the defaultsYEAR.yaml, it will also create copies of the template config.yaml file (for each sky location/dwarf) with the proper parameters filled out (i.e. RA, DEC, evfile, scfile, and catalog).

*Working on getting this to automatically download the file.

Note: You will need to re-run configure_input_files() whenever you download new data.