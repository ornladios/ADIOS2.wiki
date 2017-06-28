ADIOS 2.0 uses CMake for its build environment.  CMake expects projects to use "out-of-source" builds, which means keeping a separate build and source directory (different from autotools, which usually uses an in-source build).  To build ADIOS 2.0:
1. <strong>Clone the repository</strong>:
```
$ mkdir adios
$ cd adios
$ git clone https://github.com/ornladios/adios2.git source
```
2. <strong>Create a separate build directory</strong>:
```
$ mkdir build
```
3. <strong>Configure the project with CMake</strong>. The following options can be specified as `ON` or `OFF` with cmake's `-DVAR=VALUE` syntax, where VAR options are:
  * `ADIOS2_BUILD_SHARED_LIBS` - Build shared libraries (`OFF` for static)
  * `ADIOS2_BUILD_EXAMPLES   ` - Build examples
  * `ADIOS2_BUILD_TESTING    ` - Build test code
  * `ADIOS2_USE_MPI          ` - Enable MPI
  * `ADIOS2_USE_BZip2        ` - Enable [BZip2](http://www.bzip.org/) compression (not yet implemented)
  * `ADIOS2_USE_ZFP          ` - Enable [ZFP](https://github.com/LLNL/zfp) compression (not yet implemented)
  * `ADIOS2_USE_ADIOS1       ` - Enable the [ADIOS 1.x](https://www.olcf.ornl.gov/center-projects/adios/) engine
  * `ADIOS2_USE_DataMan      ` - Enable the DataMan engine for WAN transports
  * `ADIOS2_USE_Python       ` - Enable the Python bindings

<strong>Important, automatic discovery</strong>: ADIOS 2.0 CMake has an AUTO discovery "ON" default option. If a certain dependency is found in the system installation path (_e.g._ /usr/), not a custom one (_e.g._ /home , /opt ) it will turn on installation for that dependency automatically. 

In addition, the -DCMAKE_VAR frequent options can be selected:
  * `CMAKE_INSTALL_PREFIX   ` - Prefix location for installation with `make install`, default depends on system (_e.g._ /usr/local)
  * `CMAKE_BUILD_TYPE       ` - Debug (default, debugging symbols), or Release (compiler optimizations)

Example:
```
$ cd build
$ cmake -DADIOS_USE_MPI=ON -DCMAKE_BUILD_TYPE=Debug ../ADIOS2
-- The C compiler identification is GNU 6.3.1
-- The CXX compiler identification is GNU 6.3.1
-- Check for working C compiler: /usr/bin/cc
-- Check for working C compiler: /usr/bin/cc -- works
-- Detecting C compiler ABI info
-- Detecting C compiler ABI info - done
-- Detecting C compile features
-- Detecting C compile features - done
-- Check for working CXX compiler: /usr/bin/c++
-- Check for working CXX compiler: /usr/bin/c++ -- works
-- Detecting CXX compiler ABI info
-- Detecting CXX compiler ABI info - done
-- Detecting CXX compile features
-- Detecting CXX compile features - done

ADIOS2 build configuration:
  C++ Compiler: GNU 6.3.1 
  /usr/bin/c++

  Installation prefix: /usr/local
  Features:
    Library Type: shared
    Build Type:   Debug
    Testing: ON
    MPI:     ON
    BZip2:   OFF
    ADIOS1:  OFF
    DataMan: OFF

-- Configuring done
-- Generating done
-- Build files have been written to: /path/to/adios/build
$
```
You can also use CMake's curses-base UI with `ccmake ../source`.

4. <strong>Compile</strong>:
```
$ make -j8
```
5. <strong>Run tests</strong>:
```
$ make test
```

Previous  
[1. Introduction: 1.2 Adaptable IO beyond files in Scientific Data Lifecycles](https://github.com/ornladios/ADIOS2/wiki/Adaptable-IO-beyond-files-in-Scientific-Data-Lifecycles)

Next  
[3. ADIOS2 Core Classes: 3.1 Hello ADIOS2 Write Example]( )

