**Pre-requisites**
[Visual Studio 2013 Express](http://www.microsoft.com/visualstudio/eng/downloads)
[MsysGit](https://code.google.com/p/msysgit/downloads/list)
[CMake](http://www.cmake.org/cmake/resources/software.html)
[Dirent.h](http://softagalleria.net/dirent.php) (Instructions listed on the site)
[Java JDK 7](http://www.oracle.com/technetwork/java/javase/downloads/jdk7-downloads-1880260.html)
[CUnit](https://sourceforge.net/p/cunit/code/HEAD/tree/trunk/) (For unit testing if required)

To build Csound with Visual Studio, you need at a minimum Visual Studio 2013 Express. Any versions before this do not properly support C99 and therefore will fail to compile correctly.


With MSVC installed, we now need to get access to the Csound source. You can use a GUI client such as [Atlassian SourceTree](https://www.atlassian.com/software/sourcetree/overview) or the command line version [MsysGit](https://code.google.com/p/msysgit/downloads/list) to download the files from the correct branch. For normal Csound development, the "develop" branch is used and will contain the very latest code. For large features, they will have their own branch with an appropriate name. The "feature\vs2013" branch is currently the only branch supporting MSVC. This will hopefully be integrated into the main "develop" branch in the future.


Csound depends on a number of libraries for different features (full table below). These should all be downloaded and installed or built at this point. CMake will need to find these libraries while generating the VS solution but only if the Csound features selected requires them. To help this process, there is a script called "win_csound_env_variables.bat" in the root Csound directory. This will need to be edited first with the appropriate directory locations for the library locations for the current machine. When that is finished, simply execute the file and the environment will be updated with the new variables. All the necessary libraries for Csound should then be found by CMake. 


In CMake, you simply need to point the source directory at the local git repository for Csound and specify an output build folder (outside of the Csound source repository). By clicking "Configure", you should be asked for the project type you would like. Select "Visual Studio 12" and the default compilers. CMake will then begin generating the files. It's possible some errors will be thrown about missing libraries and if that's the case, you can check the environmental variables/PATH or simply add the directories manually. At the end of this process, select "Generate" to emit the project solution file. This will be located in the build output directory. 

**Note:** Make sure you specify an install directory under "CMake->CMAKE_INSTALL_PREFIX". The default will be located in "C:\Program Files\Csound" or something similar.


In Visual Studio, open this solution file and build the "ALL_BUILD" project. This will build everything required and you should end up with a working Csound executable. If you build the "INSTALL" project, it will copy the files to the install directory specified earlier.


This is the list of 3rd party libraries and versions that are known to work.

| Library | Version | Link |
|---------|---------|------|
| libsndfile | 1.0.25.0 | [libsndfile](http://www.mega-nerd.com/libsndfile/#Download) |
| pthreads | 2.9.1 | [pthreads](ftp://sourceware.org/pub/pthreads-win32) |
| Win SDK | 7.1 (for Win7) | [Windows SDK](http://www.microsoft.com/en-us/download/details.aspxid=8279)|
| FLTK    | 1.3.2  | [FLTK 1.3.2](http://www.fltk.org/software.php?VERSION=1.3.2&FILE=fltk/1.3.2/fltk-1.3.2-source.tar.gz)|
| PortAudio | v19 | [PortAudio Downloads](http://www.portaudio.com/download.html) |
| PortMidi | SVN | [PortMidi Downloads](https://sourceforge.net/p/portmedia/code/HEAD/tree/portmidi/trunk/)|
| PortSMF | SVN | [PortSMF Downloads](https://sourceforge.net/p/portmedia/code/HEAD/tree/portsmf/trunk/)|


Below is a list of build features for Csound and their current state of functionality.
(O = Yes, compiling / fully tested)
(X = No, not compiling / not working)
(Empty = Not attempted to compile or test)

| CMake Switch |  Compiling? | Tested? |
|--------------|-------------|---------|
|BUILD_CHUA_OPCODES |  |  |
|BUILD_CSBEATS |  |  |
|BUILD_CSOUNDVST |  |  |
|BUILD_CSOUND_AC |  |  |
|BUILD_CSOUND_AC_LUA_INTERFACE |  |  |
|BUILD_CSOUND_AC_PYTHON_INTERFACE |  |  |
|BUILD_CXX_INTERFACE | O |  |
|BUILD_DSSI_OPCODES |  |  |
|BUILD_FAUST_OPCODES |  |  |
|BUILD_FLUID_OPCODES |  |  |
|BUILD_IMAGE_OPCODES |  |  |
|BUILD_INSTALLER |  |  |
|BUILD_JACK_OPCODES |  |  |
|BUILD_JAVA_INTERFACE |  |  |
|BUILD_LINEAR_ALGEBRA_OPCODES |  |  |
|BUILD_LUA_INTERFACE |  |  |
|BUILD_LUA_OPCODES |  |  |
|BUILD_MULTI_CORE | O |  |
|BUILD_OSC_OPCODES |  |  |
|BUILD_P5GLOVE_OPCODES |  |  |
|BUILD_PYTHON_INTERFACE |  |  |
|BUILD_PYTHON_OPCODES |  |  |
|BUILD_RELEASE | O |  |
|BUILD_SERIAL_OPCODES |  |  |
|BUILD_STATIC_LIBRARY | O |  |
|BUILD_STK_OPCODES |  |  |
|BUILD_TESTS | O |  |
|BUILD_UTILITIES |  |  |
|BUILD_VIRTUAL_KEYBOARD | O  |  |
|BUILD_WIIMOTE_OPCODES |  |  |
|BUILD_WINDSOUND |  |  |
|USE_ALSA |  |  |
|USE_ATOMIC_BUILTIN |  |  |
|USE_AUDIOUNIT |  |  |
|USE_COMPILER_OPTIMIZATIONS |  |  |
|USE_COREMIDI |  |  |
|USE_DOUBLE | O | O  |
|USE_FLTK | O  |  |
|USE_GETTEXT |  |  |
|USE_IPMIDI |  |  |
|USE_JACK |  |  |
|USE_LIB64 |  |  |
|USE_LRINT |  |  |
|USE_OPEN_MP |  |  |
|USE_PORTAUDIO | O |  |
|USE_PORTMIDI | O |  |
|USE_PULSEAUDIO |  |  |
|USE_SYSTEM_PORTSMF | O |  |
