This page illustrates the ADIOS2 simple Write API using [ADIOS2/examples/hello/bpWriter/helloBPWriter.cpp](https://github.com/ornladios/ADIOS2/blob/master/examples/hello/bpWriter/helloBPWriter.cpp).
After [compiling with ADIOS_BUILD_EXAMPLES=ON using CMake](https://github.com/ornladios/ADIOS2/wiki/Compiling-with-CMake) in the chosen build directory execute:
```
$ cd ./bin 
$ mpirun -n 8 helloBPWriter.exe
$ $ ls -all myDoubles.bp/
total 44
drwxr-xr-x 2 wfg users 4096 May  4 15:22 .
drwxr-xr-x 4 wfg users 4096 May  4 15:22 ..
-rwxr-xr-x 1 wfg users 1100 May  4 15:22 myDoubles.bp.0
-rwxr-xr-x 1 wfg users  454 May  4 15:22 myDoubles.bp.1
-rwxr-xr-x 1 wfg users 1100 May  4 15:22 myDoubles.bp.2
-rwxr-xr-x 1 wfg users  454 May  4 15:22 myDoubles.bp.3
-rwxr-xr-x 1 wfg users 1100 May  4 15:22 myDoubles.bp.4
-rwxr-xr-x 1 wfg users  454 May  4 15:22 myDoubles.bp.5
-rwxr-xr-x 1 wfg users 1100 May  4 15:22 myDoubles.bp.6
-rwxr-xr-x 1 wfg users  454 May  4 15:22 myDoubles.bp.7
-rw-r--r-- 1 wfg users 1105 May  4 15:22 profiling.log
```

Even files contain 3 variables, while odd files contain 1 variable, all in bp format.


# [helloBPWriter.cpp](https://github.com/ornladios/ADIOS2/blob/master/examples/hello/bpWriter/helloBPWriter.cpp)  

```cpp
/*
 * Distributed under the OSI-approved Apache License, Version 2.0.  See
 * accompanying file Copyright.txt for details.
 *
 * helloWriter.cpp : Writes 3 variables in MPI even rank processes, 
 *                   and 1 variable in MPI odd ranks processes.
 *                   All files under directory 
 *                   <strong>myDoubles.bp</strong>/.
 *                       metadata and data (binary bp format): 
 *                       myDoubles.bp.0 ... myDouble.bp.MPISize 
 *                       profiling info (text file):
 *                       profiling.log
 *
 *  Created on: Feb 16, 2017
 *      Author: William F Godoy godoywf@ornl.gov
 */

#include <iostream>
#include <vector>

#include <mpi.h>

#include <adios2.h>

int main(int argc, char *argv[])
{
    MPI_Init(&argc, &argv);
    int rank, size;
    MPI_Comm_rank(MPI_COMM_WORLD, &rank);
    MPI_Comm_size(MPI_COMM_WORLD, &size);

    //run ADIOS in debug mode (recommended)
    const bool adiosDebug = true;
    //Create the adios Factory object passing MPI communicator, 
    //info, and debug options
    adios::ADIOS adios(MPI_COMM_WORLD, adios::Verbose::INFO, adiosDebug);

    // Application variables
    std::vector<double> myDoubles = {0, 1, 2, 3, 4, 5, 6, 7, 8, 9};
    const std::size_t Nx = myDoubles.size();

    const std::size_t rows = 3;
    const std::size_t columns = 3;

    std::vector<float> myMatrix;
    if (rank % 2 == 0) // even rank
    {
        myMatrix.reserve(rows * columns);
        myMatrix.push_back(1);
        myMatrix.push_back(2), myMatrix.push_back(3);
        myMatrix.push_back(4);
        myMatrix.push_back(5), myMatrix.push_back(6);
        myMatrix.push_back(7);
        myMatrix.push_back(8), myMatrix.push_back(8);
    }

    std::vector<float> myMatrix2 = {-1, -2, -3, -4, -5, -6, -7, -8, -9};

    try
    {
        // Create variable objects for I/O
        // 1st argument: unique variable name
        // 2nd, 3rd, 4th arguments: vectors of global dimensions, offsets and count    
        adios::Variable<double> &ioMyDoubles = 
               adios.DefineVariable<double>("myDoubles", {Nx});
        //can simplify with auto keyword
        //auto &ioMyDoubles = adios.DefineVariable<double>("myDoubles", {Nx});

        adios::Variable<float> &ioMyMatrix = 
               adios.DefineVariable<float>("myMatrix", {rows, columns});
        
        adios::Variable<float> &ioMyMatrix2 = 
               adios.DefineVariable<float>("myMatrix2", {rows, columns});

        // Define method for engine creation, it is basically I/O user Settings.
        // 1st argument: unique method name
        // 2nd argument: method type: default is BPFileWriter if not passed
        adios::Method &bpWriterSettings = adios.DeclareMethod("BPFiles");
        // SetParameters and AddTransport can have as many arguments as
        // required. They can be set at runtime 
        // with the XML config file
        bpWriterSettings.SetParameters("profile_units=mus", 
                                       "num_threads=4",
                                       "buffer_growth_factor=1.5",
                                       "max_buffer_size=400Mb");
        bpWriterSettings.AddTransport("File", 
                                      "profile_units=mus",
                                      "have_metadata_file=no");

        // Open returns an object derived from the base Engine class based
        // 1st argument: bp directory name 
        // 2nd argument: mode "w" or "write"
        // 3rd argument: existing Method reference with user I/O Settings
        // In this example a BPFileWriter object is returned (we call it bpWriter)
        auto bpWriter = adios.Open("myDoubles.bp", "w", bpWriterSettings);

        // verify that bpWriter is valid
        if (bpWriter == nullptr)
        {
            throw std::ios_base::failure("ERROR: couldn't create " 
                                         "bpWriter at Open\n");
        }        
        
        //Write data from Variable object and user data pointer
        //Write does buffering  
        bpWriter->Write<double>( ioMyDoubles, myDoubles.data() ); 
        //can simplify removing explicit template type checking (not recommended)   
        //bpWriter->Write( ioMyDoubles, myDoubles.data() );

        //Write Matrix variables only in even ranks
        if (rank % 2 == 0)
        {
            bpWriter->Write<float>( ioMyMatrix, myMatrix.data() );
            bpWriter->Write<float>( ioMyMatrix2, myMatrix2.data() );
        }

        //Send to Disk and Close, bpWriter Engine becomes unreachable 
        bpWriter->Close();
    }
    catch (std::invalid_argument &e)
    {
        if (rank == 0)
        {
            std::cout << "Invalid argument exception, STOPPING PROGRAM\n";
            std::cout << e.what() << "\n";
        }
    }
    catch (std::ios_base::failure &e)
    {
        if (rank == 0)
        {
            std::cout << "System exception, STOPPING PROGRAM\n";
            std::cout << e.what() << "\n";
        }
    }
    catch (std::exception &e)
    {
        if (rank == 0)
        {
            std::cout << "Exception, STOPPING PROGRAM\n";
            std::cout << e.what() << "\n";
        }
    }

    MPI_Finalize();

    return 0;
}
```