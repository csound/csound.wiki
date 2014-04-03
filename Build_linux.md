Linux Build Instructions
=========================

These are generic instructions to build on any Linux system with no root access. These instructions require a full development system (compilers, flex, bison, cmake). For RT audio you need to make sure you have the alsa headers / lib installed.


1) set up your local directory
---------------------------------
This creates three directories in your $HOME directory and adds your local lib directory to dynamic library path. Note that this last step needs to be performed every time you open a new terminal, otherwise the installed Csound will not find its dynamic library dependencies. If you add that line to your $HOME/.profile script, it will be run automatically when you start a new terminal.

$ cd   
$ mkdir include  
$ mkdir lib  
$ mkdir bin  
$ mkdir src  
$ export LD_LIBRARY_PATH=$HOME/lib:$LD_LIBRARY_PATH  
  
(this last command can be added to your $HOME/.profile file for convenience)

2) get and install libsndfile
---------------------------------
Libsndfile is the only required dependency for a basic Csound build.

Ubuntu users: it appears the libsndfile binaries come as default in your installation, so this step might not be required. However, there is no harm in doing it.

$ cd src 
$ wget http://www.mega-nerd.com/libsndfile/files/libsndfile-1.0.25.tar.gz  
$ tar xf libsndfile-1.0.25.tar.gz  
$ cd libsndfile-1.0.25  
$ ./configure --prefix=$HOME  
$ make install  

3) get Csound (latest from git)
----------------------------------
The latest Csound sources are kept in the develop branch. For the latest released sources, you do not need to change branches.

$ cd ..  
$ git clone https://github.com/csound/csound.git csound6  
$ cd csound6  
$ git checkout develop  
$ mv Custom.cmake.ex Custom.cmake  

4) set the include path for the build
--------------------------------------------------
Cmake needs to find your locally-installed headers in $HOME/include. You can add custom commands to Cmake by using a Custom.cmake file, which Cmake will read if it exists.

Open or create the Custom.cmake file in the top level Csound sources directory  and add the following line:

   include_directories("$ENV{HOME}/include")  

5) build and install Csound
----------------------------
The recommended method is to create a separate build directory and run cmake there. 

$ mkdir build  
$ cd build  
$ cmake -DCMAKE_INSTALL_PREFIX=$HOME ..  
$ make install  


Notes
-----------
This builds a basic system.The csound command-line frontend will be installed in $HOME/bin, the libraries in $HOME/lib and the include files in $HOME/include. The plugin dir is in $HOME/lib/csound/plugins64-6.0.

Dependencies list
-------------------
If the dependency you are adding uses ./configure, you can the same parameters to it as explained in step 2. If it uses cmake, you can use the same parameters as in step 5.
After adding dependencies to your $HOME directories, you can run cmake again to re-build Csound. Check the printed output to see if the added dependency has switched on the build of the desired component. 

OSC opcodes
------------
liblo - http://liblo.sourceforge.net/
NB: the build for version 0.28 seems to be broken.

Fluid opcodes
-------------
Fluidsynth - http://sourceforge.net/apps/trac/fluidsynth/
NB: cmake might need to be coerced into finding the fluidsynth headers once it is built. For that, you can use the following cmake command (see step 5):

cmake -DCMAKE_INSTALL_PREFIX=$HOME -DFLUIDSYNTH_H=$HOME/include ..

Widget opcodes
---------------
FLTK - http://www.fltk.org/index.php
NB: make sure you configure the FLTK build with --enable-shared, otherwise there could be problems linking to libfltk on 64bit linux.

Faust opcodes
---------------
libfaust - use faust2 branch of Faust git sources:

$ git clone git://git.code.sf.net/p/faudiostream/code faust  
$ cd faust  
$ git checkout faust2  

NB: libfaust also requires LLVM 3.0, 3.1, 3.2, 3.3 or 3.4 - http://llvm.org/
LLVM can be built with CMake (as in step 5 above). To build faust, use the following make command
(replacing LLVM_32 for LLVM_3* depending on the version you are using, if it is not 3.2)

$make LLVM_VERSION=LLVM_32 LLVM_CONFIG=llvm-config LLVM_CLANG=g++ CXX=g++ ARCHFLAGS=-fPIC  

To install it, you should run

$make PREFIX=$HOME

To switch the faust opcodes build on and coerce cmake into finding the faust library use:

cmake -DCMAKE_INSTALL_PREFIX=$HOME -DBUILD_FAUST_OPCODES=1 -DFAUST_LIBRARY=$HOME/lib/faust/libfaust.a ..  

Portaudio module
----------------
portaudio - http://www.portaudio.com/

Portmidi module
----------------
portmidi -  http://portmedia.sourceforge.net/portmidi/

Jack module
--------------
Jack connection kit - http://jackaudio.org/

Python bindings
--------------
swig - http://www.swig.org/
Python headers / library - http://www.python.org

Java bindings
--------------
swig - http://www.swig.org/
Java SDK - http://www.oracle.com/technetwork/java/javase/downloads/index.html
