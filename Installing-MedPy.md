## Minimal installation
The minimal installation describes how to install MedPy with only the required dependencies.

# Requirements
MedPy requires [http://www.boost.org/doc/libs/1_53_0/libs/python/doc/index.html](boost.python) to be installed. All major Linux distributions should have this in their repositories. Under Ubuntu, for examples, simply run:
`sudo apt-get install libboost-python`

# Installing MedPy from PyPip
This is the simply way. Assuming you have _easy_install_ or _pip_ on your machine, run:
`easy_install medpy`
respectively
`pip install medpy`
to install MedPy from the [https://pypi.python.org/pypi/MedPy](cheese shop). This will install MedPy and all required (Python) [dependencies](dependencies).

# Installing MedPy from source
Alternatively, if you want the newest version, you can install MedPy from source (https://github.com/loli/medpy). Note that in this case you must take care of installing all Python [dependencies](dependencies) on your own.
`python setup.py install`

## Normal installation
The normal installation describes how to additionally install the recommended packages.

## Full installation
The full installation describes how to get the full functionality.

## Installing MedPy in development mode
If you want to work on the source code of MedPy and for changes to take direct effect, you must check out the source code form the git repository and install MedPy in development mode.
`python setup.py develop`