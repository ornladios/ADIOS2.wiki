The ADIOS class is the initial point between an application and the ADIOS2 library.

From [helloBPWriter.cpp](https://github.com/ornladios/ADIOS2/blob/master/examples/hello/bpWriter/helloBPWriter.cpp)

```c++
 /** ADIOS class factory of IO class objects, DebugON is recommended */
 adios2::ADIOS adios(MPI_COMM_WORLD, adios2::DebugON);
```

The adios object is created using a MPI communicator, which determines the scope of the ADIOS library in an MPI applications, and a debug mode flag. The latter is highly recommended to be turned on as it performs additional exception checks that the user can fix in case of an error or ill-formed object. ADIOS2
