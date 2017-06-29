BPFileWriter is also the default engine if the function IO.SetEngine is not used. 
For this alpha version, this engine performs the equivalent of the "POSIX" transport in adios1. It is basically a N-to-N file writer, where N is the number of MPI processes from the communicator given to the Engine. 

From the helloBPWriter example:


 