To download Fermi-LAT photon and spacecraft data, you should visit the [LAT Photon, Event, and Spacecraft Data Query](https://fermi.gsfc.nasa.gov/cgi-bin/ssc/LAT/LATDataQuery.cgi) page.

The following inputs were used in the testing of TweedleDEE:
- Object name or coordinates --> (RA, DEC)
- Coordinate system          -->  J200
- Search radius (degrees)    --> 10
- Observation dates          --> 239557417,681169985
- Time system                --> MET
- Energy Range (MeV)         --> 1000,100000
- LAT data type              --> Photon
- Spacecraft data            --> checked

After selecting Start Search, a new page will load with an estimated wait time to complete the query (usually takes less time than the estimate), and you will need to click the displayed link to retrieve the results. You will see a display of your search criteria and the state of your query below (refresh the page if the query is not completed). Once completed, you can download the data. It is recommended to use the wget commands (you can just copy and paste the lot into a terminal) in the input/{name} directory. 

Note: the spacecraft data file is ~2GB.