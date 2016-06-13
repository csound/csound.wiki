*csoundmagics* is an extension for the [Jupyter Notebook](http://jupyter.org/). It adds magic commands to the notebook, functions, and an ICsound class which is an adaptation of Andrés Cabrera's [icsound](https://github.com/csound/csound/wiki/icsound) module, using the new *ctcsound* wrapper module for Python to the Csound API. *ctcsound* is included in the csound sources since version 6.07.

## Installation
You should have a proper installation of Jupyter on your system (see [Installing Jupyter Notebook](http://jupyter.readthedocs.io/en/latest/install.html)).  
Download the [*csoundmagics*](https://github.com/fggp/ctcsound/tree/master/cookbook) directory from github on your system, and from this directory run the command:

```
    python installCsoundmagics.py
```
This will copy the *csoundmagics* extension in the user's ipython dir, and copy the *csound.js* mode in the codemirror mode directory of the Jupyter tree.

## Usage
The following notebook shows how to use magic commands to edit csd's, orchestras, and scores in code cells, and how to play them:

* [06-csoundmagics.ipynb](https://github.com/fggp/ctcsound/blob/master/cookbook/06-csoundmagics.ipynb)

This other notebook is an adaptation of Andrés Cabrera's [icsound example](https://github.com/csound/csound/blob/develop/frontends/icsound/icsound%20test%20notebook.ipynb) to *csoundmagics*:

* [07-icsound.ipynb](https://github.com/fggp/ctcsound/blob/master/cookbook/07-icsound.ipynb)

## Credits
*csoundmagics* was written by François Pinot and uses work from Jacob Joaquin and Andrés Cabrera.