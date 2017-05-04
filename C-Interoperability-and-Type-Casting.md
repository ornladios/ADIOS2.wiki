1. <strong>Avoid mixing C headers, functions, and casting</strong> use corresponding C++ equivalent. Example: use  ```cmath``` not ```math.h```, ```iostream``` not ```stdio.h```

    * _Don't_ 
        ```cpp
        #include <stdio.h>
        #include <math.h>
        ...
        float powerOfTwo = powf( 2.f, 5.f );
        printf( "2^5 = %f\n", powerOfTwo );
        ```

    * _Do_
        ```cpp
        #include <iostream>
        #include <cmath>
        ...
        constexpr float powerOfTwo = powf( 2.f, 5.f );
        std::cout << "2^5 = " << powerOfTwo << "\n";              
        ```

2. <strong>Exceptions for using C headers/functions:</strong>
    * C++ API is deprecated or not fully supported in libraries ( _e.g._ MPI, CUDA_C, PETSc )
    * No POSIX equivalent in C++: _e.g._ ```unistd.h, shmem.h, sys/ipc.h```
    * Language Interoperability through C
        ```
        C++ --> C --> Fortran --> C --> C++
        C++ --> C --> JNI --> Java --> JNI --> C --> C++
        ```

3. <strong>Avoid C-style casting:</strong> use C++11 style casting: ```static_cast, dynamic_cast (classes), reinterpret_cast```.
    * _Don't_
      ```cpp 
         int foo = ( int ) bar;
         char* buffer = ( char* ) data;
      ```
    * _Do_
      ```cpp 
         int foo = static_cast<int>( foo );
         char* buffer = reinterpret_cast<char*>( data );
      ```