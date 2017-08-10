Self-describing Variables are the atomic unit of data representation in the ADIOS2 library when interacting with HPC applications. Thus, the Variable&lt;T&gt; template class is the link between a particular piece of data coming an application and the self-describing information about the data provided to the ADIOS2 library for I/O operations. This is a unique class than handles all application variables classified by data type and shape type.

Each IO object creates a set of Variable objects with a unique name using the [IO::DeclareVariable&lt;T&gt;](https://github.com/ornladios/ADIOS2/wiki/IO-Factory-Class#factory-of-variable-objects) template function.

# Variables by Data Types

Currently, only primitive types used in HPC applications are supported in ADIOS2 with plans to extend to plain-old-data (POD) struct data types. Therefore, acceptable values for T in Variable&lt;T&gt; are:

```c++
char
signed char  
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
Any fixed width size integer defined in header &lt;cstdint&gt; should map to any of the primitive types above depending on the system. In 64-bit systems: ```uint32_t -> unsigned int```, ```std::int64_t -> long int or long long int```. 

**Important:** it's recommended to be consistent when using types for portability. If data is defined as a  fixed-width integer, define variables in ADIOS2 using a fixed-width type, _e.g._  for int32_t data use DefineVariable&lt;int32_t&gt;. Mapping to a primitive variable is already handle automatically by the compiler.


# Variables by Shape Types  

ADIOS2 is designed out-of-the-box for MPI applications. Thus different application data shape types must be covered depending on their scope in a MPI application. The shape type is defined at creation from the IO object by providing the dimensions: shape, start, count in the [IO::DeclareVariable&lt;T&gt;](https://github.com/ornladios/ADIOS2/wiki/IO-Factory-Class#factory-of-variable-objects) template function. The supported Variables by shape types can be classified as:

1. Global Single Value  
1. Global Array  
1. Local Single Value  
1. Local Array  
1. Joined Array