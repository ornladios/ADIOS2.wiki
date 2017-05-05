1. **Local scope variables and arguments in function declaration:** Use _camelCase_ for local variables and function arguments.
    ```cpp
    int rank = 0;
    double length = 10.5;
    std::complex<double> partialSum(0.0, 0.0);
    ```
    and
    ```cpp
    void Foo( int first, double& secondArg );
    ```

1. **Variable declaration:** declare variables right when they are needed, not at the beginning (_e.g._ avoid Fortran style) of a section of code. 
    * _Don't_
      ```cpp 
      int  rank;
      // ...Many lines of code 
      rank = Foo( );
      ```
    * _Do_
      ```cpp 
      int  rank = Foo( );
      ```

1. **Function naming:** Use _PascalCase_, also known as _UpperCamelCase_, for function names (stand alone or member).
    * _Don't_
      ```cpp 
      void set_transform( const int myNumber );
      std::string getStreamName( const Stream &stream );
      ```
    * _Do_
      ```cpp 
      void SetTransform( const int myNumber );
      std::string GetStreamName( const Stream &stream );
      ```

1. **Lambda functions naming:** use hungarian notation with the prefix **lf_** 
    * _Don't_
      ```cpp 
      auto SetValue = [ ]( const double value )
      {
         ...
      };
      ```
    * _Do_
      ```cpp 
      auto lf_SetValue = [ ]( const double value )
      {
         ...
      };
      ```

1. **adios namespace:** all code must be enclosed in the namespace adios.
    * _Don't_
      ```cpp 
      class  Derived :  public  Base 
      { 
          ...
      };
      ```
    * _Do_
      ```cpp 
      namespace adios 
      {
      
      class Derived :  public  Base 
      { 
          ...
      };
      ...
      }   // end namespace adios  

      ```

1. **Avoid the using namespace clause:** use the namespace:: explicitly. This prevents name conflict and allows identifying the function/variable source.
    * Exception: fixed size integers in ADIOSTypes.h (_e.g._  ``uint64_t, uint8_t``), no need for the namespace std::
    * _Don't_
      ```cpp    
      #include <iostream>

      using namespace std;
      ...
      cout << "My message here\n";

    * _Do_
      ```cpp    
      #include <iostream>
      ...
      std::cout << "My message here\n";

 
1. **auto**  **keyword**: it must not interfere with understanding the logic of the code (don't abuse its use). 
    * _Don't_ replace primitive or STL types
      ```cpp
      // not obvious, could be short, int, unsigned int  
      auto rank = 1;  
      //not obvious, could be float or double   
      auto height = 2.5;  
      // not obvious, type of m_Weights not known  
      auto &amp; weights = myClass.m_Weights;  

    * _Do_ use primitive or STL types for clarity, rules for ``const`` and references ``&`` apply. Use  ``auto`` for iterators.
       ```cpp
       const unsigned int rank = 1;  
       double height = 2.5;  
       std::vector<double>& weights = myClass.m_Weights;
       // OK, the STL find function returns an iterator    
       auto itMap = myMap.find("myName");
       ```

1. **Passing variables:** Always pass by value primitives ( ``const int,  double ``), small  std::string objects (&lt;= 15 characters), and STL iterators if only a copy is needed. The latter doesn't apply when the original value needs to be changed beyond the scope of a function. For larger objects, pass by reference ( ``ADIOS &adios,  std::vector<std::string> &names`` ). These rules also apply to the ``auto`` keyword.