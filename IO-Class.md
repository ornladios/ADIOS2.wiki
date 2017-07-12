The IO class is the connection between how applications set up their input/output options by selecting an Engine and its specific parameters, subscribing variables to self-describe the data, and setting transport modes. Think of an IO class object as a control panel for all the user-defined parameters than specific applications would like to be able to fine tune. None of the IO operations are heavyweight. Its API allows for:

* Being a factory of Variable class objects  
* Being a factory of the Engine class derived objects, to execute the actual IO tasks  
* Setting Engine-specific IO parameters, SetParameters, and adding IO modes of transport, AddTransport

The main API functions can be provided by the code:

ADIOS IO Factory: Declare the IO class object: settings and factory of Settings: Variables,
Parameters, Transports, and Execution: Engines 
```c++  
    adios2::IO &bpIO = adios.DeclareIO("BPFile_N2N");
```

Sets a particular engine -> BPFileWriter is also the default 
```c++
    bpIO.SetEngine("BPFileWriter");
```

Set parameters understood by the particular chosen Engine 
```c++
    bpIO.SetParameters( { {"Threads", "4"}, {"Profiling", "On"}, 
        {"MaxBufferSize","2Gb"}, {"BufferGrowthFactor", "1.5" } } );
```

Add transports and their specific parameters. AddTransport returns a unsigned int handler for each transport that can be used with the Engine Close function at different times. AddTransport must provide library specific settings that the low-level system library interface allows. This is expected to be more complex as new modes of transport are allowed beyond files.

```c++
    const unsigned int file1 = 
        bpIO.AddTransport( "File", { {"library", "fstream"}, {"fname","file1" } );
                                                  
    const unsigned int file2 = 
        bpIO.AddTransport( "File", { {"library", "POSIX"}, {"fname","file2" } );
                                                  
```

DefineVariable is a template function that allows subscribing self-describing data returning a reference to a Variable class object. The user must provide the dimensions: MPI global: shape, MPI local: start and offset. ADIOS2 only supports high-performance computing (HPC) 1D data arrays. 

```c++        
    /**  Example: global array : name, { shape (total) }, { start (local) }, 
         { count (local) }, all are constant dimensions */
     adios2::Variable<float> &bpFloats = bpIO.DefineVariable<float>(
       "bpFloats", {size * Nx}, {rank * Nx}, {Nx}, adios2::ConstantDims);
```