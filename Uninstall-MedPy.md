The best way to remove _MedPy_ from your system depends on how you've installed it.

Remove _MedPy_ installed from PyPI with _pip_
=============================================
`sudo pip unistall medpy`

Remove _MedPy_ installed from PyPI with *easy_install*
=============================================
*easy_install* does not support the removal of packages. You'll have to remove the egg on your own, most likely by calling

`sudo rm /usr/local/lib/python2.7/dist-packages MedPy*.egg`

Remove _MedPy_ installed from source in package mode
====================================================
If you have _pip_ available, you can use it

`sudo pip unistall medpy`

otherwise you must remove the egg on your own, most likely by calling

`sudo rm /usr/local/lib/python2.7/dist-packages MedPy*.egg`

Remove _MedPy_ installed from source in development mode
========================================================
The link created to the _MedPy_ source directory can be found in your Python distribution package directory (e.g. /usr/local/lib/python2.7/dist-packages). There you'll find a *easy-install.pth* file from where you'll have to remove he line containing the path to the _MedPy_ source. Then simply remove the egg-link `MedPy.egg-link` that can be found in the same folder.