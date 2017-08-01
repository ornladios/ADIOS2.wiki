The Engine abstract class serves as the Base class for the classes defining the actual IO System executing the heavy-load tasks done at Open, Write, Advance, Inquire, Read, Close.

Engine Polymorphism has a two-fold goal:  
1. Each Engine targets orthogonal ranges of applications (e.g. File Writer, WAN Writer/Reader) using a simple, unified API.
2. Allow developers to build their own custom system solution based on their particular requirements in the own playground space. Resusable toolkit objects are available inside ADIOS2 for common tasks: bp buffering, transport management, transports, etc.

A class that extends the Engine must be thought of a solution to a specific range or class of IO applications. The best analogy is to think of iterative solvers, each solver is developed for a particular class of A matrices in a **A x = b** linear system of equations, see [Lapack](http://www.netlib.org/lapack/lug/node38.html#tabcomplineq1) routines for example. Similarly, in ADIOS2 each IO Engine should provide a solution to a range of intended IO applications using the core ADIOS2 components (Variable, Attribute, Transform, etc.) and a common API for Write, Advance, Read and Close operations to take full advantage of the polymorphic nature of the Engine class. 

The following solutions exists:

| Application     | ADIOS2 Engine | Description |
| ----------------|:-------------:|:------------|
| File IO      | | |
|            | BPFileWriter | output files in bp format |
|            | ADIOS1Writer | interoperability for writing adios1 bp files | 
|            | ADIOS1Reader | interoperability for reading adios1 bp files |
|            | HDF5Writer   | interoperability for writing HDF5 files |
|            | HDF5Reader   | interoperability for reading HDF5 files |
| WAN IO       | | |
|            | DataManWriter | sending data over the WAN   |
|            | DataManReader | receiving data over the WAN |



