1. <strong>Local scope variables and arguments in function declaration:</strong> first letter must be lower case.  
    ```cpp
    int rank = 0;
    double length = 10.5;
    void Foo( int arg1, double& arg2 );
    ```

2. <strong>Variable declaration:</strong> declare variables right when they are needed, not at the beginning (_e.g._ avoid Fortran style) of a section of code. 
    * Don't
      ```cpp 
      int  rank;
      // ...Many lines of code 
      rank = Foo( );
      ```
    * Do
      ```cpp 
      int  rank = Foo( );
      ```

3. <strong>Function naming:</strong> start with an upper case letter.
    * Don't
      ```cpp 
      void set_transform( const int myNumber );
      std::string getStreamName( const Stream &stream );
      ```
    * Do
      ```cpp 
      void SetTransform( const int myNumber );
      std::string GetStreamName( const Stream &stream );
      ```

4. <strong>Lambda functions naming:</strong> use hungarian notation with the prefix <strong>lf_</strong> 
    * Don't
      ```cpp 
      auto SetValue = [ ]( const double value )
      {
         ...
      };
      ```
    * Do
      ```cpp 
      auto lf_SetValue = [ ]( const double value )
      {
         ...
      };
      ```

5. <strong>adios namespace:</strong> all code must be enclosed in the namespace adios.
    * Don't
      ```cpp 
      class  Derived :  public  Base 
      { 
          ...
      };
      ```
    * Do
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

6. <strong>Avoid the using namespace clause:</strong> use the namespace:: explicitly. This prevents name conflict and allows identifying the function/variable source.<ul><li>
    * Exception: fixed size integers in ADIOSTypes.h (_e.g._  ```uint64_t, uint8_t```), no need for the namespace std::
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

 
7. <strong>auto</strong>  <strong>keyword</strong>: it must not interfere with understanding the logic of the code (don't abuse its use). 
    * _Don't_ replace primitive or STL types
      ```cpp
      // not obvious, could be short, int, unsigned int  
      auto rank = 1;  
      //not obvious, could be float or double   
      auto height = 2.5;  
      // not obvious, type of m_Weights not known  
      auto &amp; weights = myClass.m_Weights;  

    * _Do_ use primitive or STL types for clarity, rules for ```const``` and references ```&``` apply. Use  ```auto``` for iterators.
       ```cpp
       const unsigned int rank = 1;  
       double height = 2.5;  
       std::vector<double>& weights = myClass.m_Weights;
       // OK, the STL find function returns an iterator    
       auto itMap = myMap.find("myName");
       ```

8. <strong>Passing variables:</strong> Always pass by value primitives ( ```const int,  double ```), small  std::string (&lt;= 15 characters), and STL iterators if only a copy is needed. The latter doesn't apply when the original value needs to be changed beyond the scope of a function. For larger objects, pass by reference ( ADIOS <strong>&amp;</strong> adios,  std::vector &lt; std::string &gt;<strong>&amp;</strong> names ). These rules also apply to the ```auto``` keyword.