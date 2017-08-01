The Engine abstract class serves as the Base class for the classes defining the actual IO System executing the heavy-load tasks done at Open, Write, Advance, Inquire, Read, Close.

Engine Polymorphism has a two-fold goal:  
1. Each Engine targets orthogonal ranges of applications (e.g. File Writer, WAN Writer/Reader) using a simple, unified API.
2. Allow developers to build their own custom system solution based on their particular requirements in the own playground space. Resusable toolkit objects are available inside ADIOS2 for common tasks: bp buffering, transport management, transports, etc.

A class that extends the Engine, must be thought of a solution to a range of IO problems. The best analogy is to think of matrix solvers, each, direct or iterative, solver is developed for a particular class of A matrices in a **A x = b** linear system of equations, see [Lapack](http://www.netlib.org/lapack/lug/node38.html#tabcomplineq1) routines for example. Similarly, each IO Engine should cover a class of IO problems. 

The following solutions exists:

| IO Application  | ADIOS2 Engine | Description |
| ----------------|:-------------:| -----:|
| File IO    | | |
|            | BPFileWriter |  |
|            | ADIOS1Writer |  | 
|            | ADIOS1Reader |  |
|            | HDF5Writer   |  |
|            | HDF5Reader   |  |
| WAN IO     | | |
|            | DataManWriter |  |
|            | DataManReader |  |



