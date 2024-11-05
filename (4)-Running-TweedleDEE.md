Adjustable Parameters:
- np.random.seed() --> used for reproducability
- binning --> 1 for 16 logarithmically spaced bins between 1-100 GeV, 0 for single bin 
- Nsample = int(1e5) --> This is the number of sample regions the program "attempts" to use for each dwarf's pmf (point sources generally cause some regions to be thrown out)
- target_size = 10 --> This is the radius of each target region in degrees
- sample_size = 0.5 --> This is the radius of each sample region in degrees
- source_size = 0.8 --> This is the radius of each point source's exclusionary region in degrees


To run tweedleDEE.py make sure the configure_input_files() line is commented, and uncomment the sections used to create the background model and PMFs for the location(s) of interest. (SEE BELOW).

Then run python3 tweedleDEE.py.

Note: Creating the background can take multiple hours to complete (If running for multiple locations, see the section on parallelization).
Note: After the background has been created, the tweedleDEE will run the functions (update_exposures() and update_IDs()) which create files needed for the PMF to be created (these are the IDs.tsv and Exposures.tsv if using dwarfs. Otherwise it will automatically create an ID and Exposure for the location of interest). 

### Running multiple locations in parallel:
This section of the code is still underwork (for optimization), but you can uncomment the section in the code and select the number of cores that your computer will be using (max_workers=cpu_cores). 