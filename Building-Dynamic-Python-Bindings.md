To enable the Python bindings in ADIOS2, based on [PyBind11](http://pybind11.readthedocs.io/en/stable/), make sure to follow these guidelines:

1. **Dynamic library:** The Python bindings in ADIOS2 require a dynamic library, libadios.so, build. in supercomputers this requires additional steps (like setting an environment variable). See the previous section on [building ADIOS2 on supercomputers](https://github.com/ornladios/ADIOS2/wiki/Building-on-Supercomputers). 

2. **Minimum requirements:**  
    2.1 Python 2.7 and above    
    2.2 Corresponding numpy for the Python version used for the build  
    2.3 If building with MPI, make sure mpi4py is compatible with the Python version used for the build.   
    2.4 If building a serial version of ADIOS2 `-DADIOS2_USE_MPI=OFF`, mpi4py is not required.

3. **Running:** if CMake enables Python compilation, an adios2.so library containing the Python modules is generated under build/lib or build/lib64 pythonX.X/dist-packages/ 

    * make sure adios2.so path is under $PYTHONPATH
    * make sure the generated adios2.so library under
    * make sure the Python interpreter is compatible with the version used for compilation. 
    * try running Python tests with: `make test`
    * try running the [helloBPWriter.py](https://github.com/ornladios/ADIOS2/blob/master/examples/hello/bpWriter/helloBPWriter.py) example under ADIOS2/examples/hello/bpWriter, and [helloBPTimeWriter.py](https://github.com/ornladios/ADIOS2/blob/master/examples/hello/bpTimeWriter/helloBPTimeWriter.py) under ADIOS2/examples/hello/bpTimeWriter  


    ```
       > mpirun -n 4 python helloBPWriter.py  
       > python helloBPWriter.py
    ```

   


 

