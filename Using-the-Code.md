This page tells you (hopefully) everything you need to know to get rsz up and running. 

To run the code, you will need to have some catalogs. The code, the catalogs, the parameter file, and the outputs can be wherever you want them to be, since it is all specified in the parameter file. I prefer to keep my catalogs wherever I had them previously, make subdirectories for the plots and outputs, and then call rsz from that location (see below for more explanation). 

# Parameter File

The parameter file specifies how the code works. There are 3 main sections of the parameter file: Directories, Catalogs, and Plots. Directories tells the code where to look for stuff and where to save stuff. Catalogs tells the code how to read the catalogs, and Plots tells the code which plots to produce. There is also an interactive mode option.

The parameter file can be located wherever you want in your file structure. Note that a lot of this information is duplicated in the parameter file itself, so you can understand the parameters from there too.

### Directories

There are 2 possible ways of specifying paths that my code knows how to parse. Use either for the directories described in this section. 
* absolute: Something like `/Users/you/data/catalogs/`.
* relative: Paths specified like `data/catalogs` will be relative to the place the program is called from in the terminal. If the user calls rsz from the `data/` directory, then `catalogs/` should be specified.

That said, here are the parameters in the Directories section of the parameter file. 
* `catalog_directory`: This is the folder in which the code will look for catalogs. It will do so recursively, so all subdirectories will be included. 
* `extension`: The extension of the catalogs. All files ending with this will be read in, and those that don't will be ignored. For example, if all your catalogs are of the format `cluster.cat`, specify `.cat` here.
* `plot_directory`: When the code runs, plots will be saved to this directory. There will be one file for each catalog. Each file will have multiple PDFs, one for each plot as specified in the Plots section. The plots will be have the same names as the catalogs, but with `.pdf` instead of `extension`. 
* `results_file`: Location and name of the text file where the results will be saved. See the [[Outputs]] page for more info about what this file holds.
* `rs_catalog_dir`: The directory where catalogs indicating red sequence membership will be saved. See the [[Outputs]] page for more info about what these catalogs will hold. The RS catalogs will have the same name as the catalogs, only with '.rs.extension' as the file extension. If you don't want to output RS catalogs, enter -99.

### Catalogs

This section tells the code how to parse your catalogs. In your catalogs, all lines that aren't data need to be commented out (with `#`), including the column headers.

* `type`: Specify either `flux` or `mag`, depending on whether your catalogs contain fluxes or magnitudes.
* `mag_zeropoint`: When using fluxes, this is the zeropoint to convert to AB mags, according to mag_AB = -2.5 log(F) + mag_zeropoint. If you fluxes are in microJanskys, for example, this will be 23.9. This parameter doesn't do anything if the "type" parameter is "mag".
* `mags`: Specify either `vega` or `ab`, depending on whether your catalogs use Vega or AB mags. If you are using fluxes, it doesn't matter what you put here.

The rest of the parameters specify the columns where things are in your catalog. This uses Python idexing, which starts at zero. Negative indexing also works, so the last column can be specified as `-1` if you want. 

* `ra`: right ascension
* `dec`: declination
* `dist`: distance of the object from the cluster center in arcseconds. If you don't have this information, enter -99. The code will find a cluster center and use distances from that. 

Then we have the photometric information in the catalog. The code takes flux/mag information for each band. It does not take colors at the moment. Each band needs a flux/mag and error. Notate errors by appending "_err" to the name of the band. For example, if you have a ch1 flux in the third column and ch1 flux error in the fourth column of your catalog, you would enter the information as:

```
ch1 = 2
ch1_err = 3
```

The name you give the column determines which filter file EzGal gets to create the models. Use the name that matches the EzGal filter files.See the `ezgal/data/filters` directory for a list of all filters, or see http://www.baryons.org/ezgal/filters.php

### Plots

For each of these options, specify `1` if you want the plot, `0` if you don't. The [[Outputs]] page has examples of each of these plots, too.

* `CMD`: Color magnitude diagram of the cluster, overlaid with red sequence models of various redshift.
* `fitting_prodecure`: Plots 3 different iterations of the fitting procedure, showing where the current best fit red sequence is. In each plot, the red colored galaxies are the ones used to make the fit shown.
* `final_CMD`: Shows the final best fit red sequence, as well as the red sequences corresponding to the upper and lower error. The red galaxies here are ones identified as red sequence members. If there is one plot to output, it's this one. 
* `location`: plots the ra and dec of each source. This plot shows the cut used to select galaxies near the center. It also highlights galaxies selected as red sequence members. 

Note that creating and saving the plots can take a while, especially if there are a lot of clusters involved, so if you want the code to run fast don't include many plots (and definitely don't include `fitting_procedure`, since it creates multiple plots).

### Interactive Mode

Interactive mode provides a way for the user to look at the clusters as the code finds their redshift. If you select interactive mode, the code will show a couple of plots after each cluster is fitted. It will display the final CMD and location plots described above. You then are able to flag the cluster as interesting or bad. If you flag it as interesting, that columns will be marked in the output file. You can also flag the redshift fit as bad. This will be reflected in the output file, too. 

# `config.py`
There is an additional file that mostly contains the parameters used by the code under the hood. They are tuned to work best, so there shouldn't be any reason to adjust them. If you want to add new bands, you will need to modify this file (see [[Adding New Bands]] for information on how to do this) However, this is one parameter that you might be interested in changing. This is the formation redshift of the model red sequence. We use the Bruzual and Charlot SPS models to generate a model galaxy with an exponentially declining SFH with a 0.1 Gyr e-folding time. This specific model was chosen to give lowest scatter in the results. The default formation redshift is 3.0, but you can adjust that parameter in this file if you want. Note that you'll probably want to re-calibrate the relation (again, see the [[Adding New Bands]] page), since the current calibration is done with z=3.0. 

# Running the Code

In the `rsz/rsz_code/` directory, there is a file called `rsz` that is an executable file (it's actually a Python file with the extension removed and made executable). To run the code, simply call the name of the executable file. An optional first argument is the name of the parameter file that you want to use. If you don't specify the name of the parameter file, the code will search the current directory for a file with the name `rsz.param`. If the file doesn't exist, the code will crash.

There is an `example` directory included in the `rsz` directory that has some catalogs and a parameter file all set up and ready to go. To call the code from within the example directory, simply call

```
../rsz
```

since the executable is in the parent directory and the param file is the default name. If you made a new param file (call it `new.param`),  you would call

``` 
../rsz new.param
```

You can call the code from wherever you want. Remember that any relative paths in the param file are relative to the place the code was called, so modify your paths accordingly if you want to call the code from a different directory for whatever reason. Absolute paths aren't affected by this. 

I prefer to keep my catalogs in whatever directory I had them originally, create a subdirectory in there for the rsz output, and call rsz from this location. It is often useful to set up an alias to the executable, so that you can easily call if from wherever you are in your file system.

Once you properly call the executable, the code will then find your catalogs (as specified in the parameter file), and then give you a running update of its progress, including a counter of how many clusters it has finished. 

Note that the first time you run the code with a new filter combination, EzGal will have to recalculate model evolution, which can take a while. This only has to be done once for each band combination, though, so it won't affect future runs. There is a model distributed in this repository that has the model evolution already done for r, z, ch1, and ch2. 