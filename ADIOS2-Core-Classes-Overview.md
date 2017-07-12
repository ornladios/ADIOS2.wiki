The simple way to understand the big picture for the ADIOS2 core classes is to map each class to the actual definition of the ADIOS acronym.

|         | ADaptable     | Input/Output     |   System   |
|:--------|:-------------:|:----------------:|:----------:|
Class     | **ADIOS**     |     **IO**       | **Engine** |

ADIOS2's application programming interface (API) is fully object-oriented. The following figure depicts the class hierarchy in applications interfacing with the ADIOS2 library. <a href="http://tinypic.com?ref=mcxanl" target="_blank"><img src="http://i64.tinypic.com/mcxanl.png" border="0" alt="Image and video hosting by TinyPic"></a>

* The **ADIOS class** is a factory of adaptable IO class objects providing the MPI communicator and runtime settings (optional) for all IOs created from this class. IO class objects must have unique names within the scope of the ADIOS class object that created them with the DeclareIO function.  

* The **IO class** is a factory of Engines and it's the bridge between the application specific settings and data to be transported in the form of self-describing variables. A particular Engine is created from an IO object using the Open function.  

* The abstract **Engine class** is the actual system executing the IO heavy tasks at Open, Write, Read, Advance, Close. Due to polymorphism, new I/O system solutions can be developed quickly reusing internal components and reusing the same API. A derived class from Engine must be associated with a range of applications. The most common one is the file I/O: BPFileWriter (implemented for N-to-N), and BPFileReader (not implemented, yet). BPFileWriter is also the default Engine is IO SetEngine is not called.   

* The **Variable class** is the self-describing data representation between the ADIOS2 library and applications. ADIOS2 moves and self-describe data in the form of Variable class objects. The belong to a particular IO class object and identified by unique names in this scope. When the Engine Write function is called, a Variable (or its name) must be provided along with the data pointer.