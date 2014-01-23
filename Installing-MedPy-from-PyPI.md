**under construction**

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