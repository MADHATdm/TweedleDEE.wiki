To download Fermi-LAT photon and spacecraft data, you should visit the [LAT Photon, Event, and Spacecraft Data Query](https://fermi.gsfc.nasa.gov/cgi-bin/ssc/LAT/LATDataQuery.cgi) page.

The following inputs were used in the testing of TweedleDEE:
- Coordinates of the object in interest --> (RA, DEC)
- Coordinate System --> J200
- Search radius (degrees) -->  (10)
- Observation Dates --> (239557417,681169985)
- Observation Format --> (MET)
- Energy Range (MeV) --> (1000,100000) 
- LAT data type --> Photon
- Spacecraft Data --> checked

After selecting Start Search, you will have to wait a few minutes before the files become available. You will need to refresh the page to see the available files. It is recommended to use the wget commands in the input/{name} directory. 

Note: the spacecraft data file is ~2GB.