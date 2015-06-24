## Dependencies

Before the code can run, you will need to install the dependencies for this code. They are:

* [EzGal](https://github.com/dpgettings/ezgal): EzGal is used to calculate the red sequences. In addition to installing the package itself, install the model the code uses. Download `bc03_exp_0.1_z_0.02_chab.model` from [here](http://www.baryons.org/ezgal/download.php), and move it to the `ezgal/data/models` directory. 
  * Note: when you run the code, you may get an error. This is due to ezgal using an outdated version of pyfits (which is nor incorporated into astropy). Until that gets fixed, there is a quick fix. DOCUMENT WHAT THAT IS.
* numpy
* matplotlib
more e