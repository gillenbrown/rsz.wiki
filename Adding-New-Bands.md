The code ships with the ability to fit the redshift of galaxy clusters using data from either Spitzer's IRAC Ch1 and Ch2 bands, or Sloan r and z bands. However, the code is easily extendable to use any band combination. To do this, you'll need to edit one file, which is `rsz/rsz_code/core_rsz/config.py`. 

The file has lots of documentation on how to do things, which will be duplicated below. Follow this and you should be able to figure things out. Look at the two examples already if you're confused. If you mess up and try to run the code, it will provide helpful error messages to help you input valid parameters. However, this doesn't mean those parameters will work well. That might take some experimentation on your part. 

If you're having trouble setting up a new band, please do not hesitate to email me at gillenbrown@gmail.com. I know this setup isn't the most elegant, and my documentation doesn't explain things as well as it can.

Also, once you're done setting up a band combination, consider submitting a pull request on GitHub so others can benefit from your hard work.

## config.py documentation

To add a new band, create a new dictionary that holds all the same keys as the ones that already exist. Then add it to the `config_matches` dictionary. The key is the string with the name of the bands that are used, and the value is the configuration dictionary containing all the parameters the code needs.

This file also stores AB to Vega conversions, so if your filters aren't already in the `ab_to_vega` dictionary at the bottom, add them.

### Param documentation

 This section describes the parameters the code uses to fit the red sequence.

* color: Color being fitted. This needs to be of the format "first_band-second_band" with no spaces. The name of the bands need to match the names of the filters in the ezgal/data/filters directory, otherwise the code won't be able to fine the filters. Read http://www.baryons.org/ezgal/filters.php to see all the filters ezgal has. You can also add your own filters if need be. Read http://www.baryons.org/ezgal/manual/file_formats.html#filter-file-formatfor more info.
* blue_band: Bluer of the two bands used above.
* red_band: Redder of the two bands used above.

* z_min: minimum possible redshift to be fit. This needs to be a decimal object, since the code uses that format under the hood to avoid floating point errors. Enter the redshift into the function as a string, to avoid floating point errors when it's being created. See the existing examples. 
* z_max: maximum possible redshift to be fit. Sane format as z_min. Note: Choose these two to span a region where color is monotonic as a function of redshift.
* correction: Without any correction, the code doesn't necessarily produce absolutely correct redshifts. There can by systematic biases. To fix this, we can create a polynomial that takes uncorrected redshifts and turns them into the correct redshifts. This parameter is that polynomial. It assumes that the fit comes from `numpy.polynomial.polynomial.polyfit()` It is the coefficients of the polynomial, starting with the lowest power of z. To start, enter `[0, 1]` for this parameter. This means that the output z will be 0 + 1 * z, or just z. If you have a large sample of galaxy clusters with known redshifts, plot rsz redshifts against well-measured redshifts, and find the function that best fits, using `numpy.polynomial.polynomial.polyfit()`. This is what goes here. A linear fit is usually acceptable, and is what was used for both r-z and ch1-ch2. Note that those two both have fits close to `[0, 1]`, indicating there isn't much correction going on. 
* slope_fit: This is the fit (same format as `correction`) that describes the slope of the red sequence as a function of redshift. As an initial guess, `[0, 0]` will normally be fine. To do this properly, you need to figure out what the slope of the red sequence is as a function of redshift, then plug that info in here.

* plot_lims: In the plots we create, we need to know the limits. This parameter is a list of 4 items: The minimum red magnitude, the maximum red magnitude, the minimum color, and the maximum color. These are all set in AB mags. The best way to choose these it to set them to span a large range, see where the points are, and hone in from there.

### Redshift Fitting Parameters

These parameters are very important, as they describe how the red sequence is determined. To do that properly, we need some background on how the code works. First, it counts up the number of galaxies near each RS model, and picks the model with the most nearby galaxies as an initial guess. It then selects those nearby galaxies as potential RS members, and performs chi-squared fitting on those to pick the model that best fits them. This is done twice, as an iterative process, to ensure that things converge. After that is done, we select the final red sequence members as those near the model selected as the redshift for the cluster.

* initial_mag: Magnitude cuts used in the initial guess fitting process. This is a list of the number of magnitudes brighter and fainter than the characteristic magnitude. Galaxies will pass this cut if they have a magnitude m such that:

    ```
    model_m* - initial_mag[0] < m < model_m* + initial_mag[1]
    ```
    Galaxies that pass this cut will be counted. You definitely want to choose a large bright cut, since the bright galaxies are the most important to determining the red sequence. The code performs a error cut, so the faint end cut isn't as important, but choosing a lower value (less faint) can often increase the "signal-to-noise", since the faint ones don't matter as much.
* initial_color: How much bluer, then redder, than the RS model that galaxies can be to be counted during the initial fitting process. Galaxies will pass this cut if they have a color c such that:

    ```
    model_c - initial_color[0] < c < model_c + initial_color[1]
    ```
    Note that both entries in the list need to be positive due to how they are defined. Small numbers (0.1, 0.2) are best, since they provide the tightest restriction.

The main fitting procedure uses different parameters to select the actual RS.

* bluer_color_cut: During the main fitting process, the code does color cuts on each side of the potential red sequence models. These are done from the characteristic color of the RS models. This parameter specifies the blue side of those cuts. This needs to be a list, where the cuts are for each successive iteration. Start with a wide value so that the true RS will  be included from the very beginning, even if the initial guess isn't very good. Don't make it too big, though, since including lots of blue galaxies (that often have smaller error bars) can drag the fit away from the true RS. The final value should be roughly the size of the real RS, or maybe slightly smaller to increase "signal to noise". To tune these parameters, enable the `fitting_procedure` plot in the parameter file for your run, and see whether the color cuts are working properly.
* redder_color_cut: This functions the same as `bluer_color_cut`, just on the red side of the RS. The advice there applies here too. That said, the red cut can often be more forgiving than the blue cut, since there are less foreground objects on the red side to drag things away from the true RS.
* brighter_mag_cut: Same as the previous two parameters, except this is a plain magnitude cut (based on distance from the characteristic magnitude of the RS model) This needs to be large enough to include all the galaxies in the RS.
* dimmer_mag_cut: Same as brighter_mag_cut, just on the dim side. Often a small value for this is good, since throwing away the faint galaxies improves your signal to noise. The RS is most visible on the bright end, so going too faint here will make it harder for the code to distinguish the real red sequence.

Note on these last four parameters: For a galaxy to be selected as a red sequence member,it must have a mag m such that

```
model_m* - brighter_mag_cut < m < model_m* + dimmer_mag cut
```

then for each successsive color iterations, the color c must be

```
model_c - bluer_color_cut[i] < c < model_c + redder_color_cut[i]
```

Only galaxies that pass both of these cuts will be called red sequence galaxies.

After the redshift is fitted, we select the final RS members. This is a different value than the final value in the color cuts because those might be tuned to pick the densest part of the RS, rather than the whole things. These parameters should enclose the whole RS.
* final_rs_mag: A two item list that contains the brighter, then dimmer magnitude cut. They should follow the same rules as they did above.
* final_rs_color: A two item list that contains the bluer, then redder color cuts.