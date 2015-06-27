This page contains a detailed description of how the code works. It includes the creation of the model red sequences, as well as an explanation of how these model red sequences are fit to the data in the cluster.

# Model Red Sequences

[EzGal](https://github.com/dpgettings/ezgal) is a font end for stellar population synthesis models such as Bruzual and Charlot[link], Maraston[link], and Conroy[link]. For this code we use the [Bruzual and Charlot 2003](http://mnras.oxfordjournals.org/content/344/4/1000) model [citation]. We assume a formation redshift of 3.0, with an exponentially declining star formation history (of the form e^(-t/tau)) with a tau of 0.1 Gyr (CHECK THAT). MENTION OTHER PARAMETERS THAT I CAN'T REMEMBER AT THE MOMENT. The model is normalized to correspond to the knee of Coma's luminosity function [citation]. The model outputs IRAC ch1 and ch2 magnitudes at redshifts from 0.7 to 1.7. This is the range of redshifts where ch1-ch2 color is monotonic as a function of redshift.

PLOT OF JUST RS POINTS. LIKE THE ONE I FIRST SHOWED AT MARAC.

then talk about slopes