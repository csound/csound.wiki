icsound is a python module that wraps the csound engine to simplify interactive csound usage within the ipython notebook.

##Installation

icsound is included in the main Csound distribution, and should be intalled in your default python directory when you install csound. If it isn't (or you need to install it for a different installation of python), you will need to copy icsound.py from the frontends directory in the csound sources to your python modules directory.

icsound requires pylab (which in turn depends on numpy and matplotlib) to run.

##Usage
The following notebook shows how to start icsound and how to communicate with it to send instrument definitions, function tables and realtime events.

* https://github.com/csound/csound/blob/develop/frontends/icsound/icsound%20test%20notebook.ipynb


##Example notebooks

* http://nbviewer.ipython.org/github/mantaraya36/240F-ipython/blob/master/Statistical%20Sonification%20II.ipynb
* http://nbviewer.ipython.org/github/mantaraya36/240F-ipython/blob/master/Particle%20Trajectory%20Sonification.ipynb

##Credits
icsound was written by Andrés Cabrera and uses work from Jacob Joaquin and François Pinot.
