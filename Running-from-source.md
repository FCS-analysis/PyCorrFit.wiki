**This article describes how to run PyCorrFit from source using Python. For general installation instructions, see [Installation](https://github.com/paulmueller/PyCorrFit/wiki/Installation).**

You do not need to install Python on your system. Checkout the [releases](https://github.com/paulmueller/PyCorrFit/releases) for pre-compiled binaries.

PyCorrFit is in the [Python Package Index](https://pypi.python.org/pypi/pycorrfit) and [can be easily installed via pip](https://github.com/paulmueller/PyCorrFit/wiki/Installation_pip).

Alternatively, to run PyCorrFit from source, download the contents of this repository, install the necessary modules (see below), and execute

	python PyCorrFit/src/PyCorrFit.py

#### Windows

- Download and install Python 2.7.3:   
	http://www.python.org/download/releases/2.7.3/

- Download and install setuptools (for Python 2.7):   
	http://pypi.python.org/pypi/setuptools#windows

- Add the following to your [Windows PATH variable](http://www.computerhope.com/issues/ch000549.htm):   

		C:\Python27;C:\Python27\Scripts

- In a [command line](http://www.computerhope.com/issues/chdos.htm), execute:   

		easy_install numpy pyyaml 

- matplotlib, scipy, sympy, and wxpython (unicode) have to be manually installed (for Python 2.7)   
	http://sourceforge.net/projects/matplotlib/files/matplotlib/ (unicode version)   
	http://sourceforge.net/projects/scipy/files/scipy/  	
	http://code.google.com/p/sympy/downloads/list   	
	http://sourceforge.net/projects/wxpython/files/wxPython/2.8.12.1/ (unicode version)   
	
- In order to use the Latex-plotting features of PyCorrFit, install MikTex with automatic package download (Install missing packages on-the-fly) from http://www.miktex.org/.

#### Mac OSx
There are two ways to install the dependencies for PyCorrFit. [Installing with MacPorts](https://github.com/paulmueller/PyCorrFit/wiki/Running-from-source:-MacPorts) or manually installing Python with packages (using .dmg files) as described here:

- Download and install Python 2.7.3:   
	http://www.python.org/download/releases/2.7.3/

- numpy, matplotlib, scipy, sympy, and wxpython (unicode) have to be manually installed (for Python 2.7)   
        http://sourceforge.net/projects/numpy/files/NumPy/
	http://sourceforge.net/projects/matplotlib/files/matplotlib/ (unicode version)   
	http://sourceforge.net/projects/scipy/files/scipy/  	
	http://code.google.com/p/sympy/downloads/list   	
	http://sourceforge.net/projects/wxpython/files/wxPython/2.8.12.1/ (unicode version)   
	
- In order to use the Latex-plotting features of PyCorrFit, install MacTex from	http://tug.org/mactex/.


#### Debian/Ubuntu (Linux)

- On a standard Ubuntu-Linux 12.04 or 13.04 installation, install these packages:

		python-matplotlib
		python-numpy
		python-scipy
		python-sympy
		python-yaml
		python-wxgtk2.8-dbg

- In order to use the Latex-plotting features of PyCorrFit, install

		dvipng
		ghostscript
		texlive-latex-base
		texlive-math-extra

    and you are done.
    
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
