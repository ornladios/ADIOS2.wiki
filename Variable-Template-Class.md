The Variable&lt;T&gt; template class is the link between a particular variable data array coming an application and the self-describing information provided to the ADIOS2 library for I/O operations.

**Supported types**: currently, only primitive types are supported in ADIOS2 with plans to extend to plain-old-data (POD) struct data types. Therefore, acceptable values for T in Variable&lt;T&gt; are:

```c++
* char  
* unsigned char  
* short  
* unsigned short  
* int  
* unsigned int  
* long int  
* long long int  
* unsigned long int  
* unsigned long long int  
* float  
* double  
* long double  
* std::complex<float>  
* std::complex<double>  
* std::complex<long double>  
```

