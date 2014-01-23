The best way to remove _MedPy_ from your system depends on how you've installed it.

Remove _MedPy_ installed from PyPI with _pip_
=============================================
`sudo pip unistall medpy`

<a name="easy_install"/>
Remove _MedPy_ installed from PyPI with *easy_install*
=============================================
*easy_install* does not support the removal of packages. You'll have to remove the egg on your own from you Python installation's distribution package directory (e.g. /usr/local/lib/python2.7/dist-packages). There you can find a single egg-file starting with _MedPy_. Note that you'll need root permission to remove the file.

Remove _MedPy_ installed from source in package mode
====================================================
If you have _pip_ available, you can use it

`sudo pip unistall medpy`

Otherwise you'll have to remove the egg on your own. It is the same procedure as [described above](#easy_install) for an *easy_install* installation.

Remove _MedPy_ installed from source in development mode
========================================================
The link created to the _MedPy_ source directory can be found in your Python distribution package directory (e.g. /usr/local/lib/python2.7/dist-packages). There you'll find a *easy-install.pth* file from where you'll have to remove he line containing the path to the _MedPy_ source. Then simply remove the egg-link `MedPy.egg-link` that can be found in the same folder.