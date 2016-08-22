This page documents the possible outputs produced by the code.

# Text outputs

There are two possible outputs that are text based.

### Results file

This is the main output of the code. It contains the redshifts, errors, and flags for each of the clusters, given for each color combination used in the fitting.. Here are what the columns contain:
* `name`: Name of the cluster. This is determined by the filename of the catalog, stripped of its extension.
* `z_[color]`: redshift the code assigns to the cluster by using the `color` red sequence.
* `ez+_[color]`: 1 sigma error on the redshift above the best fit. Note that this error is based on the assumption that there is actually a cluster with a red sequence there. Sometimes when the red sequence is indistinct this error is smaller than we would like. It also depends on the photometry. Very good photometry will result in errors that are probably too small. 
* `ez-_[color]`: 1 sigma error in the redshift below the best fit. 

    For example, if `z_ch1-ch2` = 1.05, `ez+_ch1-ch2` = 0.03, and `ez-_ch1-ch2` = 0.04, the redshift of the cluster (based in fitting with ch1-ch2) could be quoted as [[images/z_math.png]]
* `flags_[color]`: The number in this columns is the sum of the following flags, that indicate times when there could be something wrong with the redshift quoted. 
    * `1`: Not much clustering. The objects marked as red sequence members weren't centrally concentrated. This indicates that the galaxies the code thought were red sequence members may not be the actual red sequence, so the redshift may be suspect.
    * `2`: Possible double red sequence. There are two maximums in the likelihood for redshift, so look at the plots to make sure the code picked the right one.
    * `4`: Indistinct red sequence. The red sequence isn't clean. There are a lot of galaxies both above and below the red sequence, making it possible that there isn't really a good red sequence. This can sometimes be triggered by big clusters that have a very large red sequence. 
    * `8`: User flag. If the code is run in interactive mode, the user can flag clusters. This is where that flag is applied.

    Note that these flags aren't totally reliable. Flag `4` is probably the most reliable when determining which have a good fit. Even when there are high flags, the redshift may be okay. Look at the plots to see how much you trust it. Sometimes clusters with flag `6` have been good enough to trust. 

If you ran the code in interactive mode, there will be an additional column:
* `interesting`: this marks the clusters flagged as interesting by the user in interactive mode.

If you did not pass in the `dist` column in your input catalogs, the code will find a center for the cluster, and report it in this output catalog.
* `center_ra`: Right ascension of the center of the cluster, as determined by the code.
* `center_dec`: Declination of the center of the cluster, as determined by the code.

### Red Sequence Catalogs

These are catalogs that show which objects were selected as red sequence galaxies by the code. The catalogs include ra, dec, photometry (in the same format as you passed in). There are also columns that show the results of the fitting. `center` notates whether or not the object was near the center of the cluster (and therefore used in the fitting). Then the `RS_[color]` columns show whether or not that object was selected as a RS member in that color combination. Note that while the fitting was only done on objects near the center of the cluster, the color and magnitude cuts used to select RS members were applied to the whole image. Objects that are notated as RS members in multiple colors are obviously more likely to be real RS members.

# Plots

There are 4 possible plots types to produce. Each plot you select will be done for each color combination used to fit the RS. They will all be saved to the same pdf file, though, so you don't end up with too many plots clogging up your directories. They will be saved in a file called `clustername.pdf`, where clustername is the name of the catalog file with the extension stripped. Specify which plots you want in the plots section of the parameter file.

* `CMD`: This plots color against magnitude in the redder band (with labels in both Vega and AB mags) for the galaxies near the center of the cluster that will be used in the fitting procedure. The models for the red sequences at the full range of redshifts are overplotted, and color coded by redshift. This is the prettiest plot to produce, and can be useful to estimate the redshift of the cluster by eye if you don't believe the results the code produces. 

    For the red sequence lines on this and other plots, the point shows the characteristic magnitude and color, and the line shows where the rest of the red sequence would lie around. 

    [[images/cmd.png]]

* `fitting_procedure`: This shows the process the code uses to hone in on the correct redshift. It's not very enlightening, to be honest, I made it mainly to debug. There will be 3 plots here. The first shows the initial redshift estimate, which came from simply counting the number of galaxies around each red sequence.

   [[images/fitting1.png]]
  
   The next plot colors some galaxies red, indicating they are identified as red sequence members. These galaxies are the ones included in chi-square fitting. The result of fitting to these galaxies is the model red sequence shown. The redshift of this red sequence is shown in the top right.

    [[images/fitting2.png]]
    
    The next plot is the same as the last one, but with a narrower color cut. This is used to hopefully hone in on the real red sequence. The red sequence shown here is the red sequence and redshift that will be adopted as the redshift of the cluster.
    
    [[images/fitting3.png]]

* `final_CMD`: This is the most useful of the plots. If you only want one plot, this is the one to choose. This shows the best fit red sequence for the cluster. It also shows the red sequences that correspond to the error on the redshift. The redshift is shown in the top right corner with the redshift and its error. The galaxies in red are the ones selected as red sequence galaxies. A wider color cut is used that should select roughly the whole red sequence. These red galaxies are the ones with `RS` = `1` in the red sequence catalogs (in addition to galaxies that meet the cuts outside of the center. Remember the fitting only uses galaxies near the cluster center, and these galaxies are the only ones shown in the plots). 

    [[images/final_cmd.png]]

* `location`: This is a simple plot showing the location of all the objects in the catalog. The galaxies selected as red sequence members are in red. The galaxies that weren't included in the fitting (due to being far from the center) are fainter than those that were included. Note that galaxies may be marked as RS members without being part of the fitting. The fit is only to the galaxies near the center.

    This plot is useful to check whether the location of the red sequence members make sense. If they aren't clustered and are spread evenly throughout the image, then the code probably didn't pick the correct red sequence.

    [[images/location.png]]