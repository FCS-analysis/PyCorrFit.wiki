There are several tutorials on how to install python packages with pip or easy_install (e.g. [here](http://www.pythonforbeginners.com/basics/how-to-use-python-virtualenv/)).

This is the recommended way to install PyCorrFit with pip.
Create directory for virtual environments.
  
    mkdir ~/virtualenvironment  

Create subdirectory for PyCorrFit.

    virtualenv ~/virtualenvironment/pycorrfit  

Activate the environment.

    cd ~/virtualenvironment/pycorrfit/bin  
    source activate  

Install PyCorrFit using pip.
This should install all dependencies, except the latex plotting features (see documentation).    

    pip install pycorrfit  


    