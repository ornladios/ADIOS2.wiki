The simple way to understand the big picture for the ADIOS2 core classes is to map each class to the actual definition of the ADIOS acronym.

|       | ADaptable     | Input/Output     |   System   |
|:-----|:-------------:|:----------------:|:----------:|
 Class | **ADIOS**     |     **IO**       | **Engine** |


* The ADIOS class is a factory of adaptable IO class objects providing the MPI communicator and runtime setting for all IOs created from this class. 
* The IO class is a factory of Engines and it's the bridge between the application specific settings and data to be transported.
* The abstract Engine class is the actual system executing the IO heavy-tasks at Open, Write, Read, Advance, Close. Polymorphism allows to adapt new engine solutions quickly.