This page contains a step-by-step instruction on how to install _MedPy _ from source on an Ubuntu machine. It has been tested on a virgin installation of Ubuntu 12.04 LTS, but should be equally valid for all newer and most older versions.

If you are inpatient and simply want to test _MedPy_, see the 
[Fast path][Fast path] section below. Otherwise follow the more detailed description.

Installing the requirements
===========================

IPython
-------
[_IPython_](http://ipython.org) is not strictly required to run _MedPy_, but I highly recommend it to any Python user. Wherever it appears in the remainder of this tutorial, you can alternatively use the Python console (started by calling `python`).

`sudo apt-get install ipython`

## 1. Installing boost.python
The [Boost.Python](http://www.boost.org/doc/libs/1_55_0/libs/python/doc/index.html) library is required to compile the graph cut python bindings. They can be installed by calling
`sudo apt-get install libboost-python-dev`

## 2. Installing required python packages
# 1. Installing pip
We will use _pip_ and the packages from [_PyPI - the Python Package Index_](https://pypi.python.org/‎) to install the required Python packages. _Pip_ can be installed by running
`sudo apt-get install python-pip`

# 2. Installing numpy and scipy
_MedPy_ requires [scipy](http://http://scipy.org) as well as [numpy](http://numpy.org). Simply run
`sudo pip install numpy`
and then
`sudo pip install scipy`
both of which will take some time, as they are compiled from source. During the installation, you will see a number of warnings and compiler information. Simply wait for the `Successfully installed numpy/scipy` message.
(The Ubuntu packages of scipy and numpy might also suffice, but it is better to use the up-to-date packages from _PyPI_)
!TODO: Test if they really suffice!
`sudo apt-get python-numpy python-scipy`

python-nibabel
python-dicom

# 3. Installing nibabel (for Nifti and Analyze support)
`sudo pip install nibabel`

# 4. Installing pydicom (for DICOM support)
`sudo pip install pydicom`

Installing MedPy from source
============================
### 1. Getting the source


## Installing ITK and python ITK bindings
The ITK library is required for some scripts and for the full medical image processing support.
(Is the ubuntu package enough? Probably not!)

Change to dir where you want to install.

Getting the sources:
`wget https://github.com/loli/medpy/archive/master.zip`

Unpack
`unzip master.zip`
`cd medpy-master`

Install:
(a) as development version
This will create a link to the _MedPy_ source directory in the dist-package directory of your python installation (e.g. /usr/local/lib/python2.7/dist-packages).
`sudo python setup.py develop`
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

Test installation:
Create a grid image with
`medpy_grid.py /tmp/test.nii.gz 5 -s 50,100,150 -p 0.1,0.2,0.3 -o 10,20,30`
and then display some information about the image using
`medpy_info.py /tmp/test.nii.gz`

Or simply call `python` resp. `ipython` and then type `import medpy`. If no error message occures, you've successfully installed _MedPy_!

Fast path
=========
`sudo apt-get install libboost-python-dev python-numpy python-scipy python-nibabel python-dicom`
`wget https://github.com/loli/medpy/archive/master.zip`
`unzip master.zip`
`cd medpy-master`
`sudo python setup.py install`


