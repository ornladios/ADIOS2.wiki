The simple way to understand the big picture for the ADIOS2 core classes is to map each class to the actual definition of the ADIOS acronym.


|              | ADaptable     | Input/Output     |   System   |
|:-------------|:-------------:|:----------------:|:----------:|
| Class        | **ADIOS**     |     **IO**       | **Engine** |


ADIOS2's application programming interface (API) is fully object-oriented. The following figure depicts the class hierarchy from the application's point of view. <a href="http://tinypic.com?ref=jhao2v" target="_blank"><img src="http://i65.tinypic.com/jhao2v.png" border="0" alt="Image and video hosting by TinyPic"></a>

* **ADIOS**: the ADIOS class is the starting point between an application and the ADIOS library. Applications provide: i) the scope of ADIOS through the MPI communicator, ii) a debug mode option for extra exception checking, and iii) an optional runtime configuration file to allow changing setting without recompiling. The ADIOS class also serves as a factory of adaptable IO class objects. Each IO class object must have a unique name within the scope of the ADIOS class object that created them with the DeclareIO function.  

* **IO**: the IO class is the bridge between the application specific settings, transports. It also serves as a factory of self-describing data and their shapes: Variable class objects; and the systems executing the heavy IO tasks: derived objects from the Engine class.

* **Engine**: the abstract Engine class is the actual system executing the IO heavy tasks at Open, Write, Read, Advance, Close. Due to polymorphism, new IO system solutions can be developed quickly reusing internal components and reusing the same API. A derived class from Engine must be associated with a range of applications. The most common one is the file IO: BPFileWriter (implemented for N-to-N), and BPFileReader (not implemented, yet). BPFileWriter is also the default Engine if IO SetEngine is not called.   

* **Variable&lt;T&gt;**: a Variable template class object is the link between self-describing representation in the ADIOS2 library and data from applications. Variable class objects are identified by unique names in the scope of the particular IO class object that created them. When the Engine Write function is called, a Variable object (or its name for an existing one) must be provided along with the application data pointer.  

Next  
[ADIOS Factory Class](https://github.com/ornladios/ADIOS2/wiki/ADIOS-Factory-Class)