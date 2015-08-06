This page tells you (hopefully) everything you need to know to get rsz up and running. 

To run the code, you will need to have some catalogs. The code, the catalogs, the parameter file, and the outputs can be wherever you want them to be, since it is all specified in the parameter file. I like to make a subdirectory in the `rsz_irac/` or `rsz_rz` directory for the outputs of the code, but that isn't necessary.

# Parameter File

The parameter file specifies how the code works. There are 3 main sections of the parameter file: Directories, Catalogs, and Plots. Directories tells the code where to look for stuff and where to save stuff. Catalogs tells the code how to read the catalogs, and Plots tells the code which plots to produce.

The parameter file can be located wherever you want in your file structure. 

### Directories

There are 3 possible ways of specifying paths that my code knows how to parse. Use any of these 3 for the directories described in this section. Remember to include the end slash for things that are supposed to be directories!
* absolute: Something like `/Users/you/data/catalogs/`.
* home: Starts with the user's home directory, like `~/data/catalogs/`. 
* relative: Paths specified like `data/catalogs` will be relative to the place the program is called from in the terminal. If the user called the command above from their home directory, it would look in the same directory as the 2 previous. If the user calls rsz_irac from the `data/` directory, then `catalogs/` should be specified.

That said, here are the parameters in the Directories section of the parameter file. 
* `catalog_directory`: This is the folder in which the code will look for catalogs. It will do so recursively, so all subdirectories will be included. 
* `extension`: The extension of the catalogs. All files ending with this will be read in, and those that don't will be ignored. For example, if all your catalogs are of the format `cluster.cat`, specify `.cat` here.
* `plot_directory`: When the code runs, plots will be saved to this directory. There will be one file for each catalog. Each file will have multiple PDFs, one for each plot as specified in the Plots section. The plots will be have the same names as the catalogs, but with `.pdf` instead of `extension`. 
* `results_file`: Location and name of the text file where the results will be saved. See the [[Outputs]] page for more info about what this file holds.
* `rs_catalog_dir`: The directory where catalogs indicating red sequence membership will be saved. See the [[Outputs]] page for more info about what these catalogs will hold. If you don't want to output RS catalogs, enter -99.

### Catalogs

This section tells the code how to parse your catalogs. In your catalogs, all lines that aren't data need to be commented out (with `#`), including the column headers.

* `type`: Specify either `flux` or `mag`, depending on whether your catalogs contain fluxes or magnitudes. If you use fluxes, the code will assume they are in µJ. 
* `mags`: Specify either `vega` or `ab`, depending on whether your catalogs use Vega or AB mags. If you are using fluxes, it doesn't matter what you put here.

The rest of the parameters specify the columns where each of the following things are located in the catalog. This uses Python idexing, which starts at zero. Negative indexing also works, so the last column can be specified as `-1` if you want. If your catalog doesn't have a certain thing, use `-99`. Below, I describe when this is okay. Of course, the names of the bands are different between `rsz_irac` and `rsz_rz`, but other than that they are the same.

* `ra`: right ascension
* `dec`: declination
* `ch1` / `r`: flux or magnitude in the bluer band (which will be either ch1 or r)
* `e_ch1` / `e_r`: error in the flux or magnitude of this bluer band. 
* `ch2` / `z`: flux or magnitude in the redder band (which will be either channel 2 (4.5 µm) or z)
* `e_ch2` / `e_z`: error in the flux or magnitude of this redder band.
* `ch1-ch2` / `r-z`: the color. 
* `e_ch1-ch2` / `e_r-z`: error in the color.
* `dist`: distance of the object from the cluster center in arcseconds.


Here are the guidelines on what the code needs.
* Either specify `dist` or both `ra` and `dec`. These are used to determine which objects are near the center of the cluster, and therefore should be used in the fitting. The code only considers objects that are within 1.5 arcmin of the center. `dist` is better to specify, since it is based on the cluster center. If you don't specify `dist`, objects are selected from within 1.5 arcmin from the center of the image, which is obviously not ideal. Currently there is no way to specify where the cluster center is, but this might be added. Note: if you don't specify `ra` and `dec`, the plot that shows location of the objects obviously won't work.
* `ch2` / `z` is required.
* Either `ch1` / `r` or `ch1-ch2` / `r-z` is required, since we need to calculate the color somehow. If you specify both, the code will use the color in the `ch1-ch2` column.
* Errors for the photometry are required.

### Plots

For each of these options, specify `1` if you want the plot, `0` if you don't. The [[Outputs]] page has examples of each of these plots, too.

* `CMD`: Color magnitude diagram of the cluster, overlaid with red sequence models of various redshift.
* `fitting_prodecure`: Plots 3 different iterations of the fitting procedure, showing where the current best fit red sequence is. In each plot, the red colored galaxies are the ones used to make the fit shown.
* `final_CMD`: Shows the final best fit red sequence, as well as the red sequences corresponding to the upper and lower error. The red galaxies here are ones identified as red sequence members. If there is one plot to output, it's this one. 
* `location`: plots the ra and dec of each source. This plot shows the cut used to select galaxies near the center. It also highlights galaxies selected as red sequence members. 

# Running the Code

In the `rsz_irac/` and `rsz_rz/` directory, there is a file called `rsz_irac` or `rsz_rz` that is an executable file (it's actually a Python file with the extension removed and made executable). To run the code, simply call the name of the executable file. An optional first argument is the name of the parameter file that you want to use. If you don't specify the name of the parameter file, the code will search the current directory for a file with the name `rsz_irac.param` or `rsz_rz.param`. If the file doesn't exist, the code will crash.

There is an `example` directory included in the `rsz_irac` directory that has some catalogs and a parameter file all set up which is named `rsz_irac.param`. To call the code from within the example directory, simply call

```
../rsz_irac
```

since the executable is in the parent directory and the param file is the default name. If you made a new param file (call it `new.param`),  you would call

``` 
../rsz_irac new.param
```

You could also stay in the `rsz_irac` directory and call 

```
rsz_irac example/rsz_irac.param
```

or

```
rsz_irac example/new.param
```

depending on which param file you wanted. Remember that any relative paths in the param file are relative to the place the code was called, so modify your paths accordingly if you want to call the code from a different directory for whatever reason. Absolute paths aren't affected by this.

Once you properly call the executable, the code will then find your catalogs (as specified in the parameter file), and then give you a running update of its progress, including a counter of how many clusters it has finished. 

If you plan to keep your catalogs in a location far from the directory where the executable resides, it may be helpful to set up aliases for the executables.