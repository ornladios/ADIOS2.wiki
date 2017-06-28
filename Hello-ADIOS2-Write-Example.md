In order to introduce the classes and application user interface (API). A Hello Write example will illustrate the typical interaction between the ADIOS2 core class components [ADIOS2/examples/hello/bpWriter/helloBPWriter.cpp](https://github.com/ornladios/ADIOS2/blob/master/examples/hello/bpWriter/helloBPWriter.cpp).
After [compiling with -DADIOS2_BUILD_EXAMPLES=ON using CMake](https://github.com/ornladios/ADIOS2/wiki/CMake-Installation) in the chosen build directory execute:
```
$ cd ./bin 
$ mpirun -n 8 ./hello_bpWriter
$ $ ls -all myVector.bp/
total 44
drwxr-xr-x 2 wfg users 4096 May  4 15:22 .
drwxr-xr-x 4 wfg users 4096 May  4 15:22 ..
-rwxr-xr-x 1 wfg users 1100 May  4 15:22 myVector.bp.0
-rwxr-xr-x 1 wfg users  454 May  4 15:22 myVector.bp.1
-rwxr-xr-x 1 wfg users 1100 May  4 15:22 myVector.bp.2
-rwxr-xr-x 1 wfg users  454 May  4 15:22 myVector.bp.3
-rwxr-xr-x 1 wfg users 1100 May  4 15:22 myVector.bp.4
-rwxr-xr-x 1 wfg users  454 May  4 15:22 myVector.bp.5
-rwxr-xr-x 1 wfg users 1100 May  4 15:22 myVector.bp.6
-rwxr-xr-x 1 wfg users  454 May  4 15:22 myVector.bp.7
-rw-r--r-- 1 wfg users 1105 May  4 15:22 profiling.log
```

# [helloBPWriter.cpp](https://github.com/ornladios/ADIOS2/blob/master/examples/hello/bpWriter/helloBPWriter.cpp)  

The following sections brake up the hello example to explain the role of each ADIOS2 class. 

Previous  
[CMake Installation](https://github.com/ornladios/ADIOS2/wiki/CMake-Installation)

Next  
[ADIOS class](https://github.com/ornladios/ADIOS2/wiki/ADIOS-Class)