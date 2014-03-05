1. **Can I reload my imported data with a different model?**   
Yes, by saving the session and importing the session file as a data file.
However, background correction and parameters are lost.

2. **Plot Export: In Windows, the "tau" is exported as a little square. Do I have the wrong font settings?**  
The "tau" = square error is a unicode probelm in Windows. You need to install MiKTeX (http://miktex.org/) and go to "Preferences->Use Latex". It is important to install MiKTeX with automatic package download (there is a small checkbox somewhere during install). Creating the first plot then takes a while because some packages are downloaded in the background. Then everything should work fine.


3. **There is no working binary for my operating system in [Releases](https://github.com/paulmueller/PyCorrFit/releases). What can I do?**  
PyCorrFit is written in Python. Any operating system with a Python installation can run PyCorrFit without compiling the program. I recommend to install PyCorrFit in a virtual environment, as described in [this HowTo](https://github.com/paulmueller/PyCorrFit/wiki/Installation_pip). Alternatively, you can install the latest PyCorrFit release with full functionality with this three-liner (all Debian-like systems, Ubuntu):

        sudo apt-get install python-matplotlib python-numpy python-scipy python-sympy python-yaml python-wxtools python-wxgtk2.8-dbg
        sudo apt-get install python-pip texlive-latex-extra texlive-math-extra texlive-science  
        sudo pip install pycorrfit 

    PyCorrFit can then be executed by typing `pycorrfit` in a terminal.  
    If you wish to have a binary for your operating system or if the binary does not work, you can [file an issue](https://github.com/paulmueller/PyCorrFit/wiki/Creating-a-new-issue).