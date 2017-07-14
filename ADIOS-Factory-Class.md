The ADIOS factory class is the initial point between an application and the ADIOS2 library.

From [helloBPWriter.cpp](https://github.com/ornladios/ADIOS2/blob/master/examples/hello/bpWriter/helloBPWriter.cpp)

```c++
 /** ADIOS class factory of IO class objects, DebugON is recommended */
 adios2::ADIOS adios(MPI_COMM_WORLD, adios2::DebugON);
```

The adios object is created passing a **MPI communicator**, which determines the scope of the ADIOS library in an MPI applications, and a **debug mode flag**. Setting the adios2::DebugON is highly recommended as it performs additional exception checks that the user can fix in case of an error or ill-formed object.

ADIOS objects can be created in MPI and non-MPI (serial) mode. Optionally, a runtime configuration file can be passed to the constructor indicating the full file path, name and extension. Thus resulting in:

**Constructors for MPI applications**
```c++
    /** Constructors */
    adios2::ADIOS (const std::string configFile, MPI_COMM mpiCommunicator, 
                   const bool debugMode = false );
    adios2::ADIOS (MPI_COMM mpiCommunicator, const bool debugMode = false );

    /** Examples */
    adios2::ADIOS adios("config.xml", MPI_COMM_WORLD, adios2::DebugON);
    adios2::ADIOS adios("config.xml", MPI_COMM_WORLD, adios2::DebugON);
```

**Constructors for non-MPI (serial) applications**
```c++
    /** Constructors */
    adios2::ADIOS (const std::string configFile, const bool debugMode = false );
    adios2::ADIOS (const bool debugMode = false );

    /** Examples */
    adios2::ADIOS adios("config.xml", adios2::DebugON);
    adios2::ADIOS adios; // Do not use (), as enforced by C++.
```

**Declaring IO objects**: The ADIOS class is the factory of IO class objects. Multiple IOs can be created from within the scope of an ADIOS objects. While many ADIOS objects, thus IOs, can coexist in an application, users must be extremely careful not to create conflicts between system level unique I/O identifiers: file names, IP address and port, MPI Send/Receive message rank and tag, etc.

To create a single IO object or invoke and existing one created from a runtime config file, each ADIOS object calls the DeclareIO function:

```c++
    /** Signature */
    adios2::IO& ADIOS::DeclareIO(const std::string ioName);

    /** Example */
    adios2::IO &bpIO = adios.DeclareIO("BPFile_N2N");
```

This function returns a reference to an existing IO class object that lives inside the ADIOS object that created it. The ioName identifier input must be unique for each IO, in debug mode trying to declare an IO object with the same name twice will throw an exception. 

Each resulting IO object is self-managed and independent, thus providing an adaptable way to perform different kinds of I/O operations.

Next:  
[IO Factory Class](https://github.com/ornladios/ADIOS2/wiki/IO-Factory-Class)