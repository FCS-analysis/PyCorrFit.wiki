PyCorrFit can be run using [MacPorts](www.macports.org).

1. install macports   
2. `sudo port install python27`   
3. `nano .bash`     
   At the beginning of the file write:   
 
	`export PATH=/opt/local/Library/Frameworks/Python.framework/Versions/2.7/bin:$PATH`

   This way MacPorts python is the first python that will be used.   
4. `source .bash`     
5. `sudo port select --list python`   
6. `sudo port select --set python python27`   

    sudo port install py27-matplotlib py27-numpy py27-scipy py27-sympy py27-yaml py27-wxpython-3.0  


There is bug though with the new wxpython: The main window seems to resize to a very small area.

Off-topic:  
If you need opencv, you would have to install it with `sudo port install opencv +python27`    
