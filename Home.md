#Welcome to the rsz wiki!

## Description

This code can estimate the redshift of galaxy clusters using data from two bands, preferably ones that span the 4000A break in the rest frame. Currently, the code supports using SDSS r and z band data (rsz_rz), as well as ch1 and ch2 data from Spitzer's IRAC instrument (rsz_irac). More may be added in the future, as it is pretty easy to add another set of bands. The redshift fitting is done by fitting model red sequences to the data. The model red sequences are constructed by using [ezgal](https://github.com/dpgettings/ezgal) to get the point of the characteristic magnitude, then using the slope of Coma's red sequence to make a line where red sequence galaxies should lie. (Note: currently, the process of using Coma to find the slope at different redshifts doesn't work well in ch1-ch2, so we set the slope to be zero. This is close enough, and still produces good results.) These model red sequences are made at a range of redshifts from ~0.7 to ~1.7 for rsz_irac, and ~0.5 to ~1.5 for rsz_rz. These ranges were chosen to be where the color is monotonic as a function of redshift. Chi-squared fitting is then used to determine which model red sequence fits the cluster best. The redshift of this best fitting model is adopted as the redshift of the cluster. Errors on this redshift are found by examining the chi-squared distribution. The errors assume a real red sequence exists, and aren't too meaningful if there isn't a clear red sequence. To take care of this, the code raises flags indicating when the redshift estimate might have problems.

The documentation in the wiki often uses ch1-ch2 as the example, but everything will apply to any other band combination equally well. 

Note: Red sequence is technically the wrong term to use for rsz_irac, since ch1 and ch2 don't span the 4000 A break at the redshifts used here. It should be called the color sequence.

## Other Pages
The sidebar has a list of other pages. They are:

* [[Installation]]
* [[Using the Code]]
* [[Outputs]]
* [[How it Works]] (in construction)
* [[Adding New Bands]](to do)

## People
This code was written by Gillen Brown, with advice and ideas from Dr. Mark Brodwin, both of the University of Missouri - Kansas City. 