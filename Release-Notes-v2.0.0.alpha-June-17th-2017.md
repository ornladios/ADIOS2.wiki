Initial version of the ADaptable Input Output System, ADIOS2. This alpha version is intended to be distributed so users and developers can test the preliminary supported features, provide feedback on the source code, documentation and development flows, and report bugs. This version is not intended for production quality purposes.     

| **Summary**   |                            |
| ------------- |----------------------------|
| License       | [Apache License v2.0](https://www.apache.org/licenses/LICENSE-2.0)| 
| Language      | C++11                      |
| Build System  | CMake v3.8.1 (recommended) |
| Supported 64-bit OS  | Linux |
|               | Mac OS X El Capitan   |
|               | Windows 10 |
| Minimum Compiler Versions  | gcc v4.8.1 |
|               | clang, llvm rev. 179858  |
|               | Visual Studio 2015 | 
| Distributed 3rd Party    | [PyBind11](http://pybind11.readthedocs.io/en/stable/)     |
|               | [pugixml](http://pugixml.org/) | 
|               | [gtest](https://github.com/google/googletest/blob/master/googletest/docs/Primer.md) |
|               | [kwsys](https://github.com/commontk/KWSys) |



| **Feature**   | ADIOS 1.12 | ADIOS 2.0.0.alpha |
| ------------- |:-------------:|:-------------:| 
| Local Variables   |   &#9989;  | &#9989;   |
| Global Variables  |   &#9989;  | &#9989;   |
| Variable Selection |   &#9989;  | Partial   |
| Attributes    |   &#9989;  | &#65794;  |
| Transforms    |   &#9989;  | &#65794;  |
| Config XML    |   &#9989;  | &#9989;   |
| Threaded Operations   |  &#65794;  | &#9989;  |
| Collective Metadata | &#9989;  | &#65794; (see Utils bpmeta)  |
| **Write API Transports** | &#9989;  | Partial  |
| BP File N-to-N   |   &#9989; (POSIX)  | &#9989;   |  
| BP File N-to-M   |   &#9989; (MPI_Aggregate)  | &#65794;  |  
| HDF5   |   &#9989;  | &#9989;  |
| WAN (DataMan)         |  &#65794;  | &#9989;  |
| **Read API** | &#9989;  | Partial wrapper around ADIOS1  |
| **Utils**   |            | All compatible with ADIOS1.12 |
| bpmeta   | &#9989;  | &#65794;  |
| bpls     | &#9989;  | &#65794;  |
| bpdump   | &#9989;  | &#65794;  |
| **Language Support**   |
| C++   | &#9989; through C  | &#9989; Native |
| Python   | &#9989; Cython | &#9989; PyBind11 |
| C   | &#9989; |  &#65794; |
| Fortran   | &#9989; |  &#65794; |

