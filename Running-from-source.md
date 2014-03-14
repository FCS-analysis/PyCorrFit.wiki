This repository contains the source scripts of PyCorrFit. The Python language enables the program to be run on many different platforms. If you do not want to install Python on your system, checkout the [releases](https://github.com/paulmueller/PyCorrFit/releases) for pre-compiled binaries.

To run PyCorrFit from source, download the contents of this repository, install the necessary modules (see below), and execute

	python PyCorrFit/src/PyCorrFit.py


Compiling PyCorrFit
------------------
It is not necessary to compile the program, once the Python environment is set up. However, if you wish to compile and distribute PyCorrFit with your own patches, you can use [PyInstaller](http://www.pyinstaller.org). Have a look at the [Pyinstaller How-To](https://github.com/paulmueller/PyCorrFit/tree/master/pyinstaller-howto) for more information.


Ubuntu-Linux
-------------------

- On a standard Ubuntu-Linux 12.04 or 13.04 installation, install these packages:

		python-matplotlib
		python-numpy
		python-scipy
		python-sympy
		python-yaml
		python-wxtools
		python-wxgtk2.8-dbg

- In order to use the Latex-plotting features of PyCorrFit, install

		texlive-latex-extra
		texlive-math-extra
		texlive-science

- The following steps are optional but might increase performance on Ubuntu 12.04. Up-to-date python packages can easily be installed using pip. 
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

Windows (XP/7)
-------------------

- Download and install Python 2.7.3:   
	http://www.python.org/download/releases/2.7.3/

- Download and install setuptools (for Python 2.7):   
	http://pypi.python.org/pypi/setuptools#windows

- Add the following to your [Windows PATH variable](http://www.computerhope.com/issues/ch000549.htm):   

		C:\Python27;C:\Python27\Scripts

- In a [command line](http://www.computerhope.com/issues/chdos.htm), execute:   

		easy_install numpy pyfits pyyaml 

- matplotlib, scipy, sympy, and wxpython (unicode) have to be manually installed (for Python 2.7)   
	http://sourceforge.net/projects/matplotlib/files/matplotlib/ (unicode version)   
	http://sourceforge.net/projects/scipy/files/scipy/  	
	http://code.google.com/p/sympy/downloads/list   	
	http://www.wxpython.org/download.php   
	
- In order to use the Latex-plotting features of PyCorrFit, install MikTex with automatic package download (Install missing packages on-the-fly).   
	http://www.miktex.org/
