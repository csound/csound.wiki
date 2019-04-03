# Abstract
Adding new Csound opcodes to extend the system currently requires manually copying binary files to the appropriate folder. This presents a number of difficulties. Users have no centralized way of finding these opcodes and must find the right one for their platform online. Some opcodes might not have a version for every platform leaving gaps in compatibility. There is no versioning in place to ensure an opcodes works with a range of Csound versions. There is also a security issue with the current distribution method of binaries.

For Csound 7, a new system will alleviate these issues by providing a simple and centralized system for users to find, install or uninstall and update opcodes for their platform. It will also foster growth to the number of packages by making it easier for users to contribute.

# Current Problems
1. **Maintenance**: Currently the main Csound repository contains a number of opcodes which contain numerous dependencies and have been a source of issues in relation to coding defects. This places a burden on maintaining the Csound core as building the source is difficult with these added dependencies (particularly for Windows) and also these opcodes have been a source of instability in the system which then require further attention. Moving these opcodes out will allow focus on the main core library and reduce the amount of code to maintain.

2. **Versioning**: There is no versioning of the API to ensure an installed opcode will work with the currently installed Csound version. This can lead to crashes and incompatibilities. The new system should deal with this issue by providing either a manifest file with metadata of the opcode or some other mechanism of interrogating it.

3. **Distribution**: There is no canonical way of distributing Csound opcodes currently. This means creators are forced to build and host the files themselves while clients must download them from different places and install them onto their machine. This creates an unfriendly user experience.

# Proposed System Requirements
TODO

# Existing Solutions
Other music programming languages have similar systems which will be discussed below: 
1. Quarks / Supercollider
2. Deken / PureData

# Proposed Solution
TODO