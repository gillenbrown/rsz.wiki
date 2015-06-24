This page tells you (hopefully) everything you need to know to get rsz_irac up and running. 

# Directories

Where to put the code, catalogs, etc.

# Parameter File

The parameter file

###

### Catalogs

This section tells the code how to parse your catalogs.

* `type`: Specify either `flux` or `mag`, depending on whether your catalogs contain fluxes or magnitudes. If you use fluxes, the code will assume they are in µJ. 
* `mags`: Specify either `vega` or `ab`, depending on whether your catalogs use Vega or AB mags. If you are using fluxes, it doesn't matter what you put here.

The rest of the parameters specify the columns where each of the following things are located in the catalog. This uses Python idexing, which starts at zero. Negative indexing also works, so the last columns can be specified as `-1` if you want. If your catalog doesn't have a certain thing, use `-99`. Below, I describe when this is okay.
* `ra`: right ascension
* `dec`: declination
* `ch1`: flux or magnitude in channel 1 (3.6 µm)
* `ech1`: error in the flux or magnitude in channel 1
* `ch2`: flux or magnitude in channel 2 (4.5 µm)
* `ech2`: error in the flux or magnitude in channel 2
* `ch1-ch2`: channel 1 - channel 2 color. NOTE: This must be a magnitude!
* `e_ch1-ch2`: error in the ch1 - ch2 color.
* `dist`: distance of the object from the cluster center.


Here are the guidelines on what the code needs.
* Either specify `dist` or both `ra` and `dec`. These are used to determine which objects are near the center of the cluster, and therefore should be used in the fitting. The code only considers objects that are within 1.5 arcmin of the center. `dist` is better to specify, since it is based on the cluster center. If you don't specify `dist`, objects are selected from within 1.5 arcmin from the center of the image, which is obviously not ideal. Currently there is no way to specify where the cluster center is, but this might be added. Note: if you don't specify `ra` and `dec`, the plot that shows location of the objects obviously won't work.
* `ch2` is required.
* Either `ch1` or `ch1-ch2` is required, since we need to calculate the ch1-ch2 color somehow. If you specify both, the code will use the color in the `ch1-ch2` column.
* Errors aren't technically required, but are definitely recommended. If they are not specified, all the objects will be supplied with the same error (so it doesn't break the chi-squared fitting, which needs error). This is obviously inferior. It can also mess with the errors on the redshift, which are sensitive to the errors on the photometry.

# Catalog Format

Comment out (with `#`) all lines that aren't the data, including the header. Specify the columns in the parameter file.