First, make sure you have python2.7 and as many of these packages installed on your system. We will use them with the *system-site-packages* option from within our virtual environment.

    python-matplotlib  
    python-numpy  
    python-scipy  
    python-sympy  
    python-yaml   
    python-wxtools  
    python-wxgtk2.8-dbg  

If you do not have these packages, pip will try to install them for you.  
Optional packages for latex plotting:

    texlive-latex-extra  
    texlive-math-extra  
    texlive-science  


There are several tutorials on how to install python packages with pip or easy_install (e.g. [here](http://www.pythonforbeginners.com/basics/how-to-use-python-virtualenv/)).

This is the recommended way to install PyCorrFit with pip.  
Create directory for virtual environments.
  
    mkdir ~/virtualenvironment  

Create the virtual environment with system-site-packages enabled.

    virtualenv ~/virtualenvironment/pycorrfit  --system-site-packages  

This should have also installed pip in the *bin* subdirectory.
Activate the environment.

    cd ~/virtualenvironment/pycorrfit/bin  
    source activate  

Install PyCorrFit using pip.
This should install all dependencies, except the latex plotting features (see documentation).    

    pip install pycorrfit  

Run PyCorrFit:

    ~/virtualenvironment/pycorrfit/bin/pycorrfit

or alternatively:

    python ~/virtualenvironment/pycorrfit/lib/python2.7/site-packages/pycorrfit/PyCorrFit.py

Deactivate the environment after you are done.

    deactivate


    