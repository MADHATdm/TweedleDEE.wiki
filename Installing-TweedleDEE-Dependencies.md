TweedleDEE was tested using Python 3.9.19 (as required by FermiPy) and requires the [AstroPy](https://www.astropy.org/), [FermiPy](https://github.com/fermiPy/fermiPy), [NumPy](https://numpy.org/), and [SciPy](https://scipy.org/) libraries in order to run.

It is recommended to first install [miniconda](https://docs.anaconda.com/miniconda/miniconda-install/). Once that has been completed, you should follow the installation instructions for FermiPy (website instructions can be found [here](https://fermipy.readthedocs.io/en/latest/install.html)).
```
$ conda create --name fermipy -c conda-forge -c fermi python=3.9 "fermitools>=2.2.0" healpy gammapy
$ conda activate fermipy
$ pip install fermipy```

Note: This creates a virtual environment where you will need to use conda activate fermipy upon each new session. This virtual environment will contain all of the packages required to run TweedleDEE. 

You should then run: `pip install requests` This is used in TweedleDEE to automatically pull the [source catalog](https://fermi.gsfc.nasa.gov/ssc/data/access/lat/14yr_catalog/) if the user has not already downloaded it, into the main directory where tweedleDEE.py is located.