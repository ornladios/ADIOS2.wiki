The Engine abstract class serves as the Base class for the classes defining the actual IO System executing the heavy-load tasks done at Open, Write, Advance, Inquire, Read, Close.

Engine Polymorphism has a two-fold goal:  
1. Each Engine targets orthogonal ranges of applications (e.g. File Writer, WAN Writer/Reader) using a simple, unified API.
2. Allow developers to build their own custom system solution based on their particular requirements in the own playground space. Resusable toolkit objects are available inside ADIOS2 for common tasks: bp buffering, transport management, transports, etc.