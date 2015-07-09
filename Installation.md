## Dependencies

This is a Python code, so you will need to have Python installed. I developed this code on Python 2.7.6, and there are no guarantees it will run on anything else. 2.7.x is probably safe, 3.x probably isn't. If you don't know which you have, type `python -V` (capital V, not lowercase!) into the command line.

Before the code can run, you will need to install the dependencies for this code. They are:

* numpy 
* matplotlib
* [EzGal](https://github.com/dpgettings/ezgal): In a terminal, navigate to the folder where you want to put ezgal (it should be somewhere in your python path, where python can find it. Possibly with your other python packages), then type:

    ```
    git clone https://github.com/dpgettings/ezgal.git
    ```

    This will download the code. In addition to installing the package itself, install the model my code uses. Download `bc03_exp_0.1_z_0.02_chab.model` from [here](http://www.baryons.org/ezgal/download.php), and move it to the `ezgal/data/models` directory. 

    * EzGal also has some dependencies. 
        * scipy
        * [pyfits](http://www.stsci.edu/institute/software_hardware/pyfits/Download): This is an outdated library, and hopefully EzGal will update and no longer need this. 
        * There might be more, I'm not sure. If something breaks due to an import, let me know and I'll add it here.
    * Note: when you run the code, you may get an error due to ezgal. EXPLAIN WHAT THIS ERROR IS. This is due to ezgal using an outdated version of pyfits (which is now incorporated into astropy). Until that truly gets fixed, there is a quick sloppy fix that is good enough for this code. DOCUMENT WHAT THAT IS (ie commenting out those lines). You can also move to an older version of pyfits (although I don't know which one that would be). 


## Downloading the code

In a terminal, navigate to the folder where you want to the code to reside. It doesn't need to be in your python path. Then type 

```
git clone https://github.com/gillenbrown/rsz.git
```


This will download the code into that folder. 

If that doesn't work for some reason (you may not have git installed), you can download a .zip from the [code's main GitHub page](https://github.com/gillenbrown/rsz/). The button for that is in the bottom of the right sidebar. 

From here, the code should be ready to use. Visit [[Using the Code]] to learn how to get it up and running.