An IO class object is the connection between the way applications want to set up their input/output by providing specific parameters in the IO tasks, subscribing variables to self-describe the data, and setting modes of transport. Think of an IO class object as a control panel for all the user-defined parameters than specific applications would like to be able to fine tune. Its API allows for:

* Setting IO parameters, SetParameters, and adding IO modes of transport, AddTransport  
* Being a factory of Variable class objects  
* Being a factory of the Engine class derived objects, to execute the actual IO tasks  

The main API functions can be provided by the code:

```c++  
  /** Declare the IO class object: settings and factory of Settings: Variables,
    * Parameters, Transports, and Execution: Engines */  
    /
    adios2::IO &bpIO = adios.DeclareIO("BPFile_N2N");

   /** global array : name, { shape (total) }, { start (local) }, { count
         * (local) }, all are constant dimensions */
   adios2::Variable<float> &bpFloats = bpIO.DefineVariable<float>(
       "bpFloats", {size * Nx}, {rank * Nx}, {Nx}, adios2::ConstantDims);
```