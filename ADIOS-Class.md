The ADIOS class is the initial point between an application and the ADIOS2 library. 

From [helloBPWriter.cpp](https://github.com/ornladios/ADIOS2/blob/master/examples/hello/bpWriter/helloBPWriter.cpp)

```c++
 /** ADIOS class factory of IO class objects, DebugON is recommended */
 adios2::ADIOS adios(MPI_COMM_WORLD, adios2::DebugON);
```