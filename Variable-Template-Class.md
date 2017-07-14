The Variable&lt;T&gt; template class is the link between a particular variable data array coming an application and the self-describing information provided to the ADIOS2 library for I/O operations.

Each IO object creates a set of Variable objects with a unique name using the [IO::DeclareVariable&lt;T&gt;](https://github.com/ornladios/ADIOS2/wiki/IO-Factory-Class#factory-of-variable-objects) template function. 

# Variables by Data Types

Currently, only primitive types are supported in ADIOS2 with plans to extend to plain-old-data (POD) struct data types. Therefore, acceptable values for T in Variable&lt;T&gt; are:
```c++
char  
unsigned char  
short  
unsigned short  
int  
unsigned int  
long int  
long long int  
unsigned long int  
unsigned long long int  
float  
double  
long double  
std::complex<float>  
std::complex<double>  
std::complex<long double>  
```
Any fixed width size integer defined in header &lt;cstdint&gt; should map to any of the primitive types above depending on the system. In 64-bit systems: ```c++  std::uint32_t -> unsigned int``` or ```c++  std::int64_t -> long int```.  

# Variables by Shape Types  
   ADIOS2 is designed out-of-the-box for MPI applications. Thus different Variable shape types must be covered depending on their scope in a MPI application. This is done at creation time from the IO object by providing the dimensions: shape, start, count in the [IO::DeclareVariable&lt;T&gt;](https://github.com/ornladios/ADIOS2/wiki/IO-Factory-Class#factory-of-variable-objects) template function.

