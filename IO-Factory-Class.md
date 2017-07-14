The IO class is the connection between how applications set up their input/output options by selecting an Engine and its specific parameters, subscribing variables to self-describe the data, and setting transport modes. Think of an IO class object as a control panel for all the user-defined parameters than specific applications would like to be able to fine tune. None of the IO operations are heavyweight. Its API allows for:

* Being a factory of Variable class objects  
* Being a factory of the Engine class derived objects, to execute the actual IO tasks  
* Setting Engine-specific IO parameters, SetParameters, and adding IO modes of transport, AddTransport

The main API functions can be provided by the code:

# **Set a particular engine** -> BPFileWriter is also the default 
```c++
    /** Signature */
    void adios2::IO::SetEngine( const std::string engineType ); 

    /** Example */
    bpIO.SetEngine("BPFileWriter");
```

# **Set Engine specific parameters**: these are related to Engine execution buffering and output options. For a list of parameters allowed fro each engine see Chapters 4 and 5.
 
```c++
    /** Signature */
    void adios2::IO::SetParameters( 
        const std::map<std::string,std::string>& parameters );

    /** Example */
    bpIO.SetParameters( { {"Threads", "4"}, 
        {"ProfilingUnits", "Milliseconds"}, {"MaxBufferSize","2Gb"}, 
        {"BufferGrowthFactor", "1.5" } } );
```

# **Add Transports**: the AddTransport function returns a unsigned int handler for each transport that can be used with the Engine Close function at different times. AddTransport must provide library specific settings that the low-level system library interface allows. This is expected to be more complex as new modes of transport are allowed beyond files.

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

# **Factory of Variable objects**: the template function DefineVariable allows subscribing self-describing data returning a reference to a Variable class object. The user must provide the dimensions: MPI global: shape, MPI local: start and offset. ADIOS2 only supports high-performance computing (HPC) 1D data arrays of primitve types including std::complex<T> types. Note: data is not passed at this stage. This is done by the Engine Write and Read APIs. 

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

# **Factory of derived Engine objects using Open**: the Open function creates a new derived object of the abstract Engine class. The resulting derived class depends on the IO::SetEngine function. Engine polymorphism is handle using std::shared_ptr<Engine> smart pointers, which allows subscribing new derived Engine types without changing the basic API.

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
