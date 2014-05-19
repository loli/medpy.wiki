This page contains a step-by-step instruction on how to install _MedPy_ from source on an Ubuntu machine. It has been tested on a virgin installation of Ubuntu 12.04 LTS, but should be equally valid for all newer and most older versions.

If you are inpatient and simply want to test _MedPy_, see the [Fast path installation](#fast-path-installation) section at the bottom of the page. Otherwise follow the more detailed description.

##### Table of contents
[Installing the requirements](#installing-the-requirements)  
[Installing MedPy from source](#installing-medpy-from-source)  
&nbsp;&nbsp;&nbsp;&nbsp;[1.Getting the source](#1getting-the-source)  
&nbsp;&nbsp;&nbsp;&nbsp;[2.Installing](#2installing)  
&nbsp;&nbsp;&nbsp;&nbsp;[3.Testing the installation](#3testing-the-installation)  
[Fast path installation](#fast-path-installation)  

<a name="installing-the-requirements"/>
Installing the requirements
===========================
All required packages are part of the standard Ubuntu repository.

1.IPython
---------
[_IPython_](http://ipython.org) is not strictly required to run _MedPy_, but I highly recommend it to any Python user. Wherever it appears in the remainder of this tutorial, you can alternatively use the Python console (started by calling `python`).

`sudo apt-get install ipython`

2.Boost.Python
--------------
The [Boost.Python](http://www.boost.org/doc/libs/1_55_0/libs/python/doc/index.html) library is required to compile the graph-cut python bindings.

`sudo apt-get install libboost-python-dev`

3.Numpy and scipy
-----------------
_MedPy_ requires [scipy](http://scipy.org) as well as [numpy](http://numpy.org) for efficient image array processing.

`sudo apt-get install python-numpy python-scipy`

4.NiBabel and PyDicom
---------------------
Two libraries for reading and writing medical image formats (NIfTI, Analyze and Dicom). They should be installed for the minimal IO functionalities. For a wider support of image formats, [install the ITK bindings](./Installing-ITK-bindings).

`sudo apt-get install python-nibabel python-dicom`

<a name="installing-medpy-from-source"/>
Installing MedPy from source
============================
<a name="1getting-the-source"/>
1.Getting the source
---------------------
Here I only describe the easiest way. Alternatively, you could clone the git repository.

Change to your target directory, then download with

`wget https://github.com/loli/medpy/archive/master.zip`

unpack

`unzip master.zip`

and enter the source directory

`cd medpy-master`

<a name="2installing"/>
2.Installing
------------
_MedPy_ can be installed in two modes: **package** or **development**. In the former, the compiled _MedPy_ egg is installed in the distribution package directory of your Python installation. In *development* mode, only a package link to to the source directory is placed in the distribution package directory. This way, all changes made to the source are directly available system-wide.

### I. Installing in package mode
Run

`sudo python setup.py install`

and ignore the warnings that appear while compiling the graph-cut python bindings. You can now remove the sources of _MedPy_ if you wish to do so.

### II. Installing in develoment mode
This will create a link to the _MedPy_ source directory in the dist-package directory of your python installation (e.g. /usr/local/lib/python2.7/dist-packages). Run

`sudo python setup.py develop`

and ignore the warnings that appear while compiling the graph-cut python bindings. Take care to not delete the sources of _MedPy_.

<a name="3testing-the-installation"/>
3.Testing the installation
--------------------------
Start the Python console with `python` resp. `ipython` and then type `import medpy`. If no error message occurs, you've successfully installed _MedPy_!
_MedPy_ is shipped with a [number of scripts](./Script-shipped-with-MedPy) that are all prefixed `medpy_`. For example, you can create a grid image with

`medpy_grid.py test.nii.gz 5 -s 50,100,150 -p 0.1,0.2,0.3 -o 10,20,30`

and then display some information about the image by calling

`medpy_info.py test.nii.gz`

<a name="fast-path-installation"/>
Fast track installation
======================
`sudo apt-get install libboost-python-dev python-numpy python-scipy python-nibabel python-dicom`

`wget https://github.com/loli/medpy/archive/master.zip`

`unzip master.zip`

`cd medpy-master`

`sudo python setup.py install`
