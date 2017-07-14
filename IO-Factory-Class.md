The IO class is the connection between how applications set up their input/output options by selecting an Engine and its specific parameters, subscribing variables to self-describe the data, and setting transport modes. Think of an IO class object as a control panel for all the user-defined parameters than specific applications would like to be able to fine tune. None of the IO operations are heavyweight. Its API allows for:

* Being a factory of Variable class objects  
* Being a factory of the Engine class derived objects, to execute the actual IO tasks  
* Setting Engine-specific IO parameters, SetParameters, and adding IO modes of transport, AddTransport

The main API functions can be provided by the code:

# Set a Particular Engine  
  
Engines are the objects doing the actual systems executing the heavy I/O operations. Each IO must select the type of Engine depending on the application needs through the SetEngine function. BPFileWriter is the default for any application using ADIOS2.

```c++
    /** Signature */
    void adios2::IO::SetEngine( const std::string engineType ); 

    /** Example */
    bpIO.SetEngine("BPFileWriter");
```

# Set Engine Parameters   

Each Engine allows the user to fine tune parameter for the execution of buffering and output tasks. These are set by the IO SetParameters functions in a "key" "value" pair style. For a list of parameters allowed fro each engine see Chapters 4 and 5.
 
```c++
    /** Signature */
    void adios2::IO::SetParameters( 
        const std::map<std::string,std::string>& parameters );

    /** Example */
    bpIO.SetParameters( { {"Threads", "4"}, 
        {"ProfilingUnits", "Milliseconds"}, {"MaxBufferSize","2Gb"}, 
        {"BufferGrowthFactor", "1.5" } } );
```

# **Add Transports**   

The AddTransport function returns an unsigned int handler for each transport that can be used with the Engine Close function at different times. AddTransport must provide library specific settings that the low-level system library interface allows. These options are expected to become more complex as new modes of transport are allowed beyond files (_e.g._ RDMA).

```c++
    /** Signature */
    unsigned int adios2::IO::AddTransport( const std::string transportType,                 
       const std::map<std::string,std::string>& parameters );
    
    /** Examples */
    const unsigned int file1 = 
        bpIO.AddTransport( "File", { {"library", "fstream"}, {"fname","file1" } );
                                                  
    const unsigned int file2 = 
        bpIO.AddTransport( "File", { {"library", "POSIX"}, {"fname","file2" } );                                                  
```

# **Factory of Variable objects** 

The template function DefineVariable$lt;T$gt; allows subscribing self-describing data into ADIOS2 by returning a reference to a Variable class object whose scope is the same as the IO object that created it. The user must provide the dimensions: MPI global: shape, MPI local: start and offset. ADIOS2 only supports high-performance computing (HPC) arrays of primitive types including std::complex$lt;T$gt; types. Note: actual data is not passed at this stage. This is done by the Engine Write and Read APIs. 

```c++        
    /** Signature */
    template <class T>
    adios2::IO::Variable<T>& DefineVariable<T>(const std::string &name, 
        const Dims shape = {}, const Dims start = {}, 
        const Dims count = {}, const bool constantShape = false);
                                
    /**  Example */ 
    /** global array of floats: name, { shape (total) }, { start (local) }, 
        { count (local) }, all are constant dimensions */
    adios2::Variable<float> &bpFloats = bpIO.DefineVariable<float>(
         "bpFloats", {size * Nx}, {rank * Nx}, {Nx}, adios2::ConstantDims);
```

# Factory of derived Engine objects  

The Open function creates a new derived object of the abstract Engine class. The resulting derived class depends on the IO::SetEngine function. Engine polymorphism is handle using std::shared_ptr<Engine> smart pointer, which allows subscribing future derived Engine types without changing the basic API.

```c++        
    /** Signatures */
    /** Provide a new MPI communicator other than from ADIOS->IO->Engine */
    std::shared_ptr<Engine> adios2::IO::Open( const std::string& name, 
        const adios2::OpenMode openMode, MPI_Comm mpiComm );

    /** Reuse the MPI communicator from ADIOS->IO->Engine or non-MPI serial mode */
    std::shared_ptr<Engine> adios2::IO::Open( const std::string& name, 
        const adios2::OpenMode openMode);
    
    /** Example */
    /** Engine derived class, spawned to start IO operations */
    std::shared_ptr<Engine> bpWriter = bpIO.Open("myVector.bp", 
        adios2::OpenMode::Write);

    /** It is good practice to check the std::shared_ptr<Engine> */
    if (!bpWriter)
    {
        throw std::ios_base::failure("ERROR: bpWriter not created at Open\n");
                
    }
```

Next:  
[Variable&lt;T&gt; Template Class](https://github.com/ornladios/ADIOS2/wiki/Variable-Template-Class)
