Initial release of the ADaptable Input Output System, ADIOS, version 2.0.0.alpha. This alpha version is intended to be distributed so users and developers can test the preliminary list of supported features, provide feedback on the source code, documentation, and development flows, and report bugs. This version is not intended for production quality purposes.     

|**Summary**    |                            |
|:------------- |----------------------------|
| Product Name  | ADIOS2                     | 
| Version       | 2.0.0  alpha release       |
| Release Date  | June 30th 2017             |
| Language      | C++11                      |
| License       | [Apache License v2.0](https://www.apache.org/licenses/LICENSE-2.0)| 
| Build System  | [CMake v3.8.2](https://cmake.org/download/) (recommended) |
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

# Feature Support

This is list of partial features support in ADIOS 2.0.0.alpha that are included in [ADIOS 1.12](https://www.olcf.ornl.gov/center-projects/adios/). The goal of this list is to provide a simple overview to those familiar with ADIOS. It also provides a roadmap of the features from ADIOS 1.12 to be implemented in the next beta release in December 2017.

| **Feature**   | ADIOS 1.12 Support | ADIOS 2.0.0.alpha Support |
| ------------- |:-------------:|:-------------:| 
| **Write API** |               |               |
| Local Variable   |   &#9989; (Offsets, LocalDimensions)  | &#9989; (Start, Count)   |
| Global Variable     |   &#9989; (Global)  | &#9989; (Variable)   |
| Joined Dimensions |   &#65794;  | &#9989; |
| Dimension Variable | &#9989; | deprecated |
| Constant Dimension Variable | &#65794;  | &#9989; |
| Selection |   &#9989;  | partial   |
| Memory Selection |   &#9989;  | &#65794; |
| Attributes    |   &#9989;  | &#65794;  |
| Transforms    |   &#9989;  | &#65794;  |
| Config XML    |   &#9989;  | &#9989;   |
| Threaded Operations   |  &#65794;  | &#9989;  |
| Time Aggregation      |  &#9989; | &#9989; |
| Collective Metadata | &#9989;  | &#65794; (see Utils bpmeta)  |
| BP1 Format    |   &#9989;  | &#9989; (bitmap stats deprecated)    |     
| BP2 Format    |   ---  | (experimental)   |     
| **I/O Modes** | &#9989; (Transports)  | partial  |
| BP1 File N-to-N   |   &#9989; (POSIX)  | &#9989;   |  
| BP1 File N-to-M   |   &#9989; (MPI_Aggregate)  | &#65794;  |
| HDF5   |   &#9989;  | &#9989;  |
| WAN (DataMan)         |  &#65794;  | &#9989;  |
| **Read API** | &#9989;  | partial wrapper around ADIOS1  |
| **Utils**   |            | all compatible with ADIOS1.12 |
| bpmeta   | &#9989;  | &#65794;  |
| bpls     | &#9989;  | &#65794;  |
| bpdump   | &#9989;  | &#65794;  |
| **Language Support**   |
| C++   | &#9989; through C  | &#9989; native |
| Python   | &#9989; Cython | &#9989; PyBind11 |
| C   | &#9989; |  &#65794; |
| Fortran   | &#9989; |  &#65794; |
| **Automatic testing**   |
| gtest   | &#65794; |  &#9989; |