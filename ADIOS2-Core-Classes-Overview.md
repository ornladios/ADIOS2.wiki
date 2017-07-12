The simple way to understand the big picture for the ADIOS2 core classes is to map each class to the actual definition of the ADIOS acronym.

|         | ADaptable     | Input/Output     |   System   |
|:--------|:-------------:|:----------------:|:----------:|
Class     | **ADIOS**     |     **IO**       | **Engine** |

The following figure depicts the class hierarchy in applications interfacing with the ADIOS2 library.
![](<a href="http://tinypic.com?ref=mcxanl" target="_blank"><img src="http://i64.tinypic.com/mcxanl.png" border="0" alt="Image and video hosting by TinyPic"></a>)

* The **ADIOS class** is a factory of adaptable IO class objects providing the MPI communicator and runtime setting for all IOs created from this class. IO class objects live inside a container of the ADIOS class object that created them.
* The **IO class** is a factory of Engines and it's the bridge between the application specific settings and data to be transported in the form of self-describing variables.
* The abstract **Engine class** is the actual system executing the IO heavy tasks at Open, Write, Read, Advance, Close. Due to polymorphism, new I/O system solutions can be developed quickly reusing internal components. A derived class from Engine must be associated with a range of applications. The most common one is the file I/O: BPFileWriter (implemented for N-to-N), and BPFileReader (not implemented, yet).