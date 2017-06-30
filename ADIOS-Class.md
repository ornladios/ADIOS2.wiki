The ADIOS class is the initial point between an application and the ADIOS2 library. 

From 

```cplusplus
 /** ADIOS class factory of IO class objects, DebugON is recommended */
        adios2::ADIOS adios(MPI_COMM_WORLD, adios2::DebugON);
```