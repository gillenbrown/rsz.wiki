## Dependencies

This is a Python code, so you will need to have Python installed. It will work with Python 2.7. 

Before the code can run, you will need to install the dependencies for this code. They are:

* numpy 
* astropy
* matplotlib
* [EzGal](https://github.com/dpgettings/ezgal): The easiest way to install is with pip via:
    ```
    pip install git+git://github.com/dpgettings/ezgal.git@master
    ```

    If you don't want to use pip, you can just clone the repository manually. In a terminal, navigate to the folder where you want to put ezgal (it should be somewhere in your python path, where python can find it. Possibly with your other python packages), then type:

    ```
    git clone https://github.com/dpgettings/ezgal.git
    ```
   
    * EzGal also has some dependencies. 
        * scipy
        * [pyfits](http://www.stsci.edu/institute/software_hardware/pyfits/Download): This is an outdated library, and hopefully EzGal will update and no longer need this. 
        * There might be more, I'm not sure. If something breaks due to an import, let me know and I'll add it here.
    * Note: when you run the code, you may get an error due to ezgal involved with the headers. I can't reproduce the error at the moment, but I and others have gotten it before. If you encounter an error with EzGal, please let me know and I will document how to fix it.

* If you want, I have another library called [betterplotlib](betterplotlib.readthedocs.io) that can be used to make nice plots. This code will use betterplotlib if it is installed. This is optional, though.


## Downloading the code

In a terminal, navigate to the folder where you want to the code to reside. It doesn't need to be in your python path. Then type 

```
git clone https://github.com/gillenbrown/rsz.git
```


This will download the code into that folder. 

If that doesn't work for some reason (you may not have git installed), you can download a .zip from the [code's main GitHub page](https://github.com/gillenbrown/rsz/). The button for that is in the bottom of the right sidebar. 

From here, the code should be ready to use. Visit [[Using the Code]] to learn how to get it up and running.