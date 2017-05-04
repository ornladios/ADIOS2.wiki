1. <strong>Avoid ```new/delete``` bare pointers</strong>: use objects, references to objects, smart pointers:  ```unique_ptr, shared_ptr,``` and the standard template library (STL) containers (<em>e.g.</em> ```std::vector,  std::map, std::queue``` ) when corresponding for automatic memory management. In addition, use smart pointers for polymorphism and/or to allow ```nullptr``` as a valid state (<em>e.g.</em> waiting for message). Only use bare pointers as "reference" pointers, not to manage memory manually.

    * _Don't_
      ```cpp
      double *variable = new double [Nx];
      ```
    * _Do_
      ```cpp
      std::vector<double> variable(Nx);

      ```

2. <strong>```std::move``` and C++11</strong>: C++11 adds overloaded standard functions and constructors that automatically identify an object's move constructor (```&&```) (_e.g._ STL containers element insertion, deletion). Only use std::move explicitly when it is not clear if the copy (```&```) or move (```&&```) constructor will be called (_e.g._ large user-defined objects moved to a container, in that case prefer emplace_back).

3. <strong>Use RAII</strong>: resource allocation is initialization. Constructors must allocate, while destructors will take care of all object deallocations and system resources (_e.g._ file, shared memory). Fine tuning memory should be used only if it causes a big impact. STL containers and smart pointers are RAII complaint. If a class only contains RAII members destructors should be empty or declared with the keyword ```default```.