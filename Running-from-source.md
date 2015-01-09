**This article describes how to run PyCorrFit from source using Python. For general installation instructions, see [Installation](https://github.com/paulmueller/PyCorrFit/wiki/Installation).**

You do not need to install Python on your system. Checkout the [releases](https://github.com/paulmueller/PyCorrFit/releases) for pre-compiled binaries.

PyCorrFit is in the [Python Package Index](https://pypi.python.org/pypi/pycorrfit) and [can be easily installed via pip](https://github.com/paulmueller/PyCorrFit/wiki/Installation_pip).

Alternatively, to run PyCorrFit from source, download the contents of this repository, install the necessary modules (see below), and execute

    python setup.py build_ext --inplace

to build the Cython modules.
To run PyCorrFit, execute

	python PyCorrFit/pycorrfit/PyCorrFit.py

or

    python -m pycorrfit


#### Requirements (Windows and Mac OSx)

- Python 2.7.6
	http://www.python.org/download/releases/2.7.6/

- NumPy 1.7.1
        http://sourceforge.net/projects/numpy/files/NumPy/1.7.1/

- SciPy 0.12.0
        http://sourceforge.net/projects/scipy/files/scipy/0.12.0/

- matplotlib 1.2.1
        http://matplotlib.org/downloads.html

- wxPython 2.8.12.1 (make sure to install the **unicode** version)
        http://sourceforge.net/projects/wxpython/files/wxPython/2.8.12.1/

#### Windows 7
Install Anaconda.

#### Windows XP
After the installation of the above packages, the following modifications need to be made.

- Download and install setuptools (for Python 2.7):   
	http://pypi.python.org/pypi/setuptools#windows

- Add the following to your [Windows PATH variable](http://www.computerhope.com/issues/ch000549.htm):   

		C:\Python27;C:\Python27\Scripts

- In a [command line](http://www.computerhope.com/issues/chdos.htm), install PyYAML and sympy.  

		easy_install pyyaml sympy

- In order to use the Latex-plotting features of PyCorrFit, install MikTex with automatic package download (Install missing packages on-the-fly) from http://www.miktex.org/.

#### Mac OSx 10.6.8
There are two ways to install the dependencies for PyCorrFit. [Installing with MacPorts](https://github.com/paulmueller/PyCorrFit/wiki/Running-from-source:-MacPorts) or manually installing Python with the packages listed above (.dmg files) as described here.

The following points make `python2.7` the default when executing `python`.
- Create a soft link in /Library/Frameworks/Python.framework/Versions/

        cd /Library/Frameworks/Python.framework/Versions/
        sudo ln -s 2.7 Current
 
- Switch the /usr/bin/python link to point to Python 2.7.

        cd /usr/bin
        sudo rm -f python
        sudo ln -s /Library/Frameworks/Python.framework/Versions/Current/bin/python python

- Download and unpack setuptools from
        https://pypi.python.org/pypi/setuptools
    and install with

        sudo python /path/to/ez_setup.py

- Install pip

        sudo easy_install-2.7 pip

- In order to install PyYAML, XCode needs to be installed (A registration with Apple is necessary).
    For OS 10.6.8, install XCode 3.2
    https://developer.apple.com/downloads/index.action#

- Install sympy and PyYAML

        sudo pip2.7 install sympy pyyaml nose

- Get the sources of PyCorrFit from [Releases](https://github.com/paulmueller/PyCorrFit/releases), by cloning PyCorrFit using [Git 1.8.4.2](http://code.google.com/p/git-osx-installer/), or by [installing PyCorrFit using pip](https://github.com/paulmueller/PyCorrFit/wiki/Installation_pip).

- In order to use the Latex-plotting features of PyCorrFit, install MacTex from	http://tug.org/mactex/.

- Compiling code with PyInstaller did not work with sympy version 0.12.0. I used an older version

        pip install sympy==0.7.3

    and had to rename (or remove) the file 

        /Library/Frameworks/Python.framework/Versions/2.7/lib/python2.7/site-packages/sympy/mpmath/libmp/exec_py3.py

    that PyInstaller was complaining about.

#### Debian/Ubuntu (Linux)
- Install the following packages:

        python-matplotlib  
        python-numpy  
        python-pip  
        python-scipy  
        python-sympy  
        python-virtualenv  
        python-wxgtk2.8 
        python-yaml  

- In order to use the Latex-plotting features of PyCorrFit, install

        dvipng  
        ghostscript  
        texlive-latex-base  
        texlive-math-extra  
        texlive-science  


[This article](https://github.com/paulmueller/PyCorrFit/wiki/Installation_pip) describes the recommended way to run PyCorrFit from source in a build environment.

- The following steps are optional but might increase performance on **Ubuntu 12.04**. Up-to-date python packages can easily be installed using pip. 
	- Install

			gfortran 
			g++ 
			liblapack-dev 
			libblas-dev 
			libpng12-dev 
			libxft-dev 
			make 
			python-dev 
			python-pip 
			python-virtualenv

	- Create a virtual python environment with the system-site-packages option.

			virtualenv PyCorrFit_env --system-site-packages

	- Activate the virtual environment (Perform this step before executing "python PyCorrFit.py").

			cd PyCorrFit_env 
			source bin/activate

	- Install latest python packages into that environment:

			pip install -U sympy

	- If numpy and scipy are not up-to-date:

			pip install -U numpy scipy
