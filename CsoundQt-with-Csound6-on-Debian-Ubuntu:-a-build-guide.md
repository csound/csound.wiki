This is how to get CsoundQt from git - or from a source release - built and installed for use with Csound6 on Debian/Ubuntu (here Debian 8,1). 
<br/>

####Csound6 and its Directories####
Csound6 must be installed first. See https://github.com/csound/csound/blob/develop/BUILD.md#debian for instructions.
<br/>

####CsoundQt Sources####
Get the CsoundQt sources. You can either

a) download the latest release from http://sourceforge.net/projects/qutecsound/files/CsoundQt/ or

b) clone the git repository. Install git, and clone anywhere:  
`git clone git://git.code.sf.net/p/qutecsound/code qutecsound-code`
<br/>

####Dependencies####
Download and install the qt5 libraries:  
`sudo apt-get install qt5-qmake`  
`sudo apt-get install qt5-default`  
You may need other qt5 libraries. (In case you get an error message like "Unknown module(s) in QT: ...", go to your package manager and install libqt5...)
<br/>

####Different Build Options####
You can choose now between three major options:

  A) build without PythonQt and RtMidi  
  B) build with RtMidi  
  C) build with RtMidi and PythonQt

These options are now described in detail. Some information about paths and variables to set can be found in qcs.pro in the qutecsound-code top directory.
<br/>



#####A) BUILDING WITHOUT PYTHONQT AND RTMIDI#####

This option is something like "CsoundQt-vanilla". Building should be easy and you will get a full working CsoundQt application. But the integrated midi will not work, and you will miss PythonQt integration.

`cd /to/the/top/qutecsound/directory`  
`qmake qcs.pro`   
`make`

You should now find an executable called CsoundQt-d in the qutecsound/bin folder.
<br/>

#####B) BUILDING WITH RTMIDI#####

This option lets you use CsoundQt's build-in Midi modul, and makes it possible to assign incoming midi to widgets. Building should be fairly easy.

Get the RtMidi library from http://www.music.mcgill.ca/~gary/rtmidi and unpack it in the same directory as your qutecsound folder is in. As described in the readme file, build the RtMidi libraries by running   
`./configure`  
`make`

from the RtMidi toplevel directory.

Now change to the qutecsound directory and run:  
`qmake qcs.pro CONFIG+=rtmidi`  
`make`

If you get an error by qmake about not finding RtMidi.h or similar, add something like this to the qmake command:  
`RTMIDI_DIR=/path/to/rtmidi-2.1.0`
<br/>


#####C) BUILDING WITH RTMIDI AND PYTHONQT#####

This options installs the full integration of Python in CsoundQt, via the PythonQt library. This offers a lot of nice features (see some examples in the script menu). Building needs some time, but is worth the effort.

Build the RtMidi library as described in section B.

Get the PythonQt sources from http://pythonqt.sourceforge.net. You need a python-dev package. As per instructions provided in the `README` for PythonQt, my Python version is 2.7, we must manually  change the line at the top of `/path/to/pythonqt/build/python.prf` to `unix:PYTHON_VERSION=2.7` (instead of 2.6). For more details on building PythonQt, see: http://pythonqt.sourceforge.net/Building.html

Once `python.prf` is set appropriately, run the following commands:

`cd /path/to/pythonqt/`

`qmake`

`make`

You should find now the PythonQt libs in the `/path/to/pythonqt/lib/` folder. You must add now this folder to the search path of your runtime linker. For instance:
<font face="Courier" style="font-weight:bold">cd /etc/ld.so.conf.d/
sudo nano</font> (or gedit)
Then simply type or copy the path of your PythonQt/lib folder, e.g. */home/jh/src/PythonQt2.1_Qt4.8/lib/*, and save the file as *pythonqt.conf*. Then run:
<font face="Courier" style="font-weight:bold">sudo /sbin/ldconfig</font>

<font face="Courier" style="font-weight:bold">cd</font> to the top qutecsound directory and run
<font face="Courier" style="font-weight:bold">qmake qcs.pro LIBSNDFILE_LIBRARY_DIR=/usr/lib/x86_64-linux-gnu CONFIG+=rtmidi RTMIDI_DIR=../rtmidi-2.0.1 CONFIG+=pythonqt PYTHONQT_SRC_DIR=../PythonQt2.1_Qt4.8 CSOUND_LIBRARY_DIR=/home/jh/src/cs6/lib CSOUND_INCLUDE_DIR=/home/jh/src/cs6/include/csound
make</font>

You should now find an executable called CsoundQt-d-py with PythonQt and RtMidi support in the bin folder.
<br/>
<br/>

#####SOME TIPS IN CASE OF PROBLEMS#####

You may need to run 'sudo ldconfig' at some stages, to update the linker.

Depending on your Csound6 build, you may have to add CSOUND_INTERFACES_INCLUDE_DIR=/dir/to/csound6-sources/interfaces to your qmake command.

For more information about the build options, have a look in the qcs.pro file.

CsoundQt needs some directories from the Csound6 build.
CSOUND_LIBRARY_DIR: you find files like libcsnd.so.6.0 or libcsnd64.so.6.0 here.
CSOUND_INCLUDE_DIR: you find files like csound.h or CppSound.hpp here.

If the Csound headers and libraries you are using were built from source but not installed, set CSOUND_SOURCE_TREE to the directory containing the Csound source tree.  In this case, the CSOUND_INCLUDE_DIR and CSOUND_LIBRARY_DIR variables do not need to be set explicitly. 

You may also need to specify the directory where the libsndfile library can be found.
