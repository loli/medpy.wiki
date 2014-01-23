This page contains a step-by-step instruction on how to install _MedPy _ from source on an Ubuntu machine. It has been tested on a virgin installation of Ubuntu 12.04 LTS, but should be equally valid for all newer and most older versions.

If you are inpatient and simply want to test _MedPy_, see the [Fast path](#fastpath) section below. Otherwise follow the more detailed description.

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

3.numpy and scipy
-----------------
_MedPy_ requires [scipy](http://http://scipy.org) as well as [numpy](http://numpy.org).

`sudo apt-get python-numpy python-scipy`

4.NiBabel and PyDicom
---------------------
Two libraries for reading and writing medical image format (NIfTI, Analyze and Dicom). They should be installed for the minimal IO functionalities. For a wider support of image formats, see the [Installing ITK bindings][./Installing-ITK-bindings] page.

`sudo apt-get python-nibabel python-dicom`

Installing MedPy from source
============================
1.Getting the source
---------------------
Here I only describe the easiest way. Alternatively, you could clone the _git_ repository.
Change to your target directory, then download with
`wget https://github.com/loli/medpy/archive/master.zip`
unpack
`unzip master.zip`
and enter the source directory
`cd medpy-master`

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

3.Test installation
-------------------
Start the Python console with `python` resp. `ipython` and then type `import medpy`. If no error message occurs, you've successfully installed _MedPy_!
_MedPy_ is shipped with a [number of scripts][./Script-shipped-with-MedPy] that are all prefixed `medpy_`. For example, you can create a grid image with

`medpy_grid.py test.nii.gz 5 -s 50,100,150 -p 0.1,0.2,0.3 -o 10,20,30`

and then display some information about the image using

`medpy_info.py test.nii.gz`


<a name="fastpath"/>
Fast path
=========
`sudo apt-get install libboost-python-dev python-numpy python-scipy python-nibabel python-dicom`
`wget https://github.com/loli/medpy/archive/master.zip`
`unzip master.zip`
`cd medpy-master`
`sudo python setup.py install`

2.Pip
-----
Also not absolutely required, we can use _pip_ and the packages from [_PyPI - the Python Package Index_](https://pypi.python.org/‎) to install the required Python packages. _Pip_ can be installed by running
`sudo apt-get install python-pip`

`sudo pip install numpy`
and then
`sudo pip install scipy`
both of which will take some time, as they are compiled from source. During the installation, you will see a number of warnings and compiler information. Simply wait for the `Successfully installed numpy/scipy` message.
(The Ubuntu packages of scipy and numpy might also suffice, but it is better to use the up-to-date packages from _PyPI_)
!TODO: Test if they really suffice!

3. Unistall MedPy
## Installing ITK and python ITK bindings
The ITK library is required for some scripts and for the full medical image processing support.
(Is the ubuntu package enough? Probably not!)

Install:
(a) as development version

(Ignore warnings)

(b) as system package
`sudo python setup.py install`
(Ignore warnings)

Uninstall:
(a) development version
Remove the `MedPy.egg-link` and edit the `easy-install.pth` file (remove line containing the path to the _MedPy_ source). Both files can be found in the dist-package dir (e.g. /usr/local/lib/python2.7/dist-packages).

(b) system package
Since the same installation framework (distutils) as _pip_ uses is employed, `MedPy` can be simply removed by calling
`sudo pip uninstall medpy`
