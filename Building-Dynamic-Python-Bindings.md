To enable the Python bindings in ADIOS2, based on [PyBind11](http://pybind11.readthedocs.io/en/stable/), make sure to follow these guidelines:

1. **Dynamic library support:** The Python bindings in ADIOS2 require that your platform supports shared libraries, which for Cray systems (and some BlueGene systems) can require additional steps. See the previous section on [Building on HPC Systems](https://github.com/ornladios/ADIOS2/wiki/Building-on-HPC-Systems).  Note that you can still build the Python bindings with a static libadios2.so library, as long as your platform supports it.

2. **Minimum requirements:**  
    * Python 2.7 and above.
    * Corresponding NumPy for the Python version used for the build  
    * If MPI is enabled, then a the python being used will also require mpi4py to be installed.

3. **Running:** if CMake enables Python compilation, an adios2.so library containing the Python modules is generated in the build directory under lib/pythonX.X/site-packages/ 

    * make sure your `PYTHONPATH` environment variable contains the path to the adios2.so module.
    * make sure the Python interpreter is compatible with the version used for compilation. 
    * try running Python tests with: `ctest -R Python`
    * try running the [helloBPWriter.py](https://github.com/ornladios/ADIOS2/blob/master/examples/hello/bpWriter/helloBPWriter.py) example under ADIOS2/examples/hello/bpWriter, and [helloBPTimeWriter.py](https://github.com/ornladios/ADIOS2/blob/master/examples/hello/bpTimeWriter/helloBPTimeWriter.py) under ADIOS2/examples/hello/bpTimeWriter

    ```
       > mpirun -n 4 python helloBPWriter.py  
       > python helloBPWriter.py
    ```