Building and Installing Csound 6 on Fedora 18
=============================================

Introduction
------------
This shows how to download the source code from Sourceforge, and build Csound 6 from sources. 

Requirements
------------
For some steps, you'll need root access. 
You may need to install additional packages - the example shows installing a number of additional packages, but the exact requirements depend on your system.

You'll need to make sure Cmake, flex, bison, and libsndfile are installed. If you're logged in as a non-root user, you can execute root commands using su -c. So here's how to make sure the basic required packages for building are installed

~~~~~~~~~~~
su -c "yum install cmake libsndfile libsndfile-devel flex bison"
~~~~~~~~~~~

You'll be prompted for your root password.

Downloading
-----------
Download the latest Csound 6 sources from 

<https://sourceforge.net/projects/csound/files/csound6/>

At the time this was written, the downloaded file was 

Csound6.00.1.tar.gz

Compiling
----------
First uncompress and untar the source code:

~~~~~~~~
gunzip Csound6.00.1.tar.gz
tar xf Csound6.00.1.tar.gz
~~~~~~~

Change into the source directory

~~~~~~~
cd Csound6.00.1
~~~~~~~

In the source directory what gets compiled is controlled by the file CMakeLists.txt. By default lots of stuff will get built, *as long as you have the required dependencies installed*. 

The following commands will add most required packages (but note that lua interfaces and faust opcodes may still not work):

~~~~~~~
su -
yum install ladspa ladspa-devel
yum install fluidsynth fluidsynth-devel
yum install boost boost-devel java-devel
yum install jack-audio-connection-kit-devel
yum install fltk fltk-devel
yum install swig swig-devel
yum install pulseaudio-libs-devel
yum install portaudio portmidi portaudio-devel portmidi-devel
yum install fltk-fluid
yum install stk stk-devel
yum install python-libs
yum install python-devel
yum install liblo liblo-devel
yum install lua lua-devel
yum install eigen3-devel eigen3
yum install gmm-devel
yum install wiiuse wiiuse-devel
yum install bluez-libs-devel
yum install llvm-devel
yum install faust faust-tools
exit
~~~~~~~

The building process takes two steps

1. use cmake to create a Makefile
2. use make to build Csound 6

To create the Makefile: 

~~~~~~~
cmake ./
~~~~~~~

At this point you may see messages saying that something can't be built - in that case use your skill and judgement to work out which packages are missing. For instance if you get a message saying fltk cannot be built, you could install the fltk-devel package.

If you install a new package, you'll need to run cmake again:

~~~~~~~
rm CMakeCache.txt
cmake ./
~~~~~~~

When you're happy, run make

~~~~~~~
make
~~~~~~~

This builds the csound library.

Installing
----------
By default, Csound 6 will install in /usr/local, so you'll need root permissions:

~~~~~~~
su -c "make install"
~~~~~~~

Finally you need to make sure the library can be found by the linker

~~~~~~~~
su -
cd /etc/ld.so.conf.d
touch csound6.conf
gedit csound6.conf
~~~~~~~~~

In the editor, add one line

~~~~~~~
/usr/local/lib
~~~~~~~

and close the file.

Finally update the linker search path

~~~~~~~
ldconfig
~~~~~~~

and log out of root

~~~~~~
exit
~~~~~~

Testing
-------
As a basic test, just try typing csound at a command prompt, and you should get the help message.

