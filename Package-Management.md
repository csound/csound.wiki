# Abstract
Adding new Csound opcodes to extend the system currently requires manually copying binary files to the appropriate folder. This presents a number of difficulties. Users have no centralized way of finding these opcodes and must find the right one for their platform online. Some opcodes might not have a version for every platform leaving gaps in compatibility. There is no versioning in place to ensure an opcodes works with a range of Csound versions. There is also a security issue with the current distribution method of binaries.

For Csound 7, a new system will alleviate these issues by providing a simple and centralized system for users to find, install or uninstall and update opcodes for their platform. It will also foster growth to the number of packages by making it easier for users to contribute.

# Current Problems
1. **Maintenance**: Currently the main Csound repository contains a number of opcodes which contain numerous dependencies and have been a source of issues in relation to coding defects. This places a burden on maintaining the Csound core as building the source is difficult with these added dependencies (particularly for Windows) and also these opcodes have been a source of instability in the system which then require further attention. Moving these opcodes out will allow focus on the main core library and reduce the amount of code to maintain.

2. **Versioning**: There is no versioning of the API to ensure an installed opcode will work with the currently installed Csound version. This can lead to crashes and incompatibilities. The new system should deal with this issue by providing either a manifest file with metadata of the opcode or some other mechanism of interrogating it.

3. **Distribution**: There is no canonical way of distributing Csound opcodes currently. This means creators are forced to build and host the files themselves while clients must download them from different places and install them onto their machine. This creates an unfriendly user experience.

# Proposed System Requirements
This section outlines the requirements for a Csound package manager to fulfill. Csound can have a number of extensions to the system. This includes:
1. Opcodes (binary data) - allows sharing high performing processing code
2. User-Defined Opcodes (UDOs) (text/script file) - allows sharing Csound language based processing code
3. CSD files - allows sharing Orchestra and Score code

Each of these types will need to be managed by the one system ideally. The second two have been handled via the CSPM project (https://github.com/eddyc/cspm). It may be possible to extend this project to allow sharing binary opcodes also. 

# Existing Solutions
Other music programming languages have similar systems which will be discussed below: 
1. **Quarks for SuperCollider** is a scripting API and GUI for downloading external modules that are written in the SuperCollider language. The API allows installing by name, GitHub URL or from a local folder. The user is required to rebuild the class library after installation. Each module is stored in an external GIT repository. The Quarks GIT repo contains only a master list text file that contains the module name as well as a git URL that points to the latest head or else a specific tag. When installing a module, Quarks does a GIT clone of the repo to the client system and at the tag given if available. It is possible for the client to save the Quark state like a package.lock file in NPM. This will save each Quark and it's version to a file to allow exact reproduction of the modules at a later point.

2. **Deken for PureData** is a minimal package management system for Pure Data externals. It is a TCL UI application that allows the user to search for packages by name and select an appropriate version for the system. Packages are downloaded via http://puredata.info/ where any registered user can upload an external (what PD calls 3rd party modules). There is no verification by the package manager that the download is from a trusted source. A user is required to manually check the GPG signature to verify. Externals can be PD files or binary data. 

Non-music programming package managers
1. NPM
TODO

# Proposed Solution
TODO