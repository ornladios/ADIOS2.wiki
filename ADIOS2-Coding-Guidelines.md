ADIOS2 is written using the C++11 standard using a balanced object-oriented (runtime) and template metaprogramming (compile time) architecture. This wiki page contains guidelines that all developers must follow for code standardization. Contents are always open for corrections, new ideas, and suggestions. Many topics are taken from [Stroustrup](http://www.stroustrup.com/4th.html), and [Meyers](http://shop.oreilly.com/product/0636920033707.do) books on C++11, [the clang-format style](https://clang.llvm.org/docs/ClangFormatStyleOptions.html), and [Google's C++ style guide](https://google.github.io/styleguide/cppguide.html).

# Objectives
## ```Collaboration```
- Make your work easy to understand and share among members of the ADIOS2 community
- Allocate more time for path-finding new functionality and performance improvements rather than understanding developers' coding styles
- Expand developers and users base by building a standardized and attractive infrastructure

## ```Execution```
- Translate new research ideas into production by reusing features already in the C++11 standard or in the ADIOS2 infrastructure

## ```Quality```
- Improve the quality of the final software product: reduce potential security risks (segmentation faults, memory leaks and overflows)  

  
# Contents
- [Clang Format Text Style](https://github.com/ornladios/ADIOS2/wiki/Clang-Format-Text-Style)  
- [File Header Structure and Includes](https://github.com/ornladios/ADIOS2/wiki/File-Header-Structure-and-Includes)  
- [Variables Scope, Functions, and Namespaces](https://github.com/ornladios/ADIOS2/wiki/Variables-Scope,-Functions,-and-Namespaces)  
- [Classes and Structs](https://github.com/ornladios/ADIOS2/wiki/Classes-and-Structs)  
- [RAII Memory Management](https://github.com/ornladios/ADIOS2/wiki/RAII-Memory-Management)  
- [const, constexpr correctness](https://github.com/ornladios/ADIOS2/wiki/const,-constexpr-correctness)  
- [C Interoperability and Type Casting](https://github.com/ornladios/ADIOS2/wiki/C-Interoperability-and-Type-Casting)  
- [Exceptions for Error Reporting](https://github.com/ornladios/ADIOS2/wiki/Exceptions-for-Error-Reporting)  
- [Template Implementation Separation](https://github.com/ornladios/ADIOS2/wiki/Template-Implementation-Separation)