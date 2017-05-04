
1. <strong>Always use  const or constexpr (compile-time const).</strong> Const/constexpr makes the code more clear to the developers, compilers, and users, as they express behavior and intention.


2. <strong>Constant variables: </strong> read-only, value is not expected to change during the scope of the variable and must be assigned at creation.

    * _Don't_
        ```cpp  
         const double height;
         double weight = 180.5; 
         std::string arg0( argv[0] );
        ```
    * _Do_
        ```cpp
        const double height = 12 * feet + inches;
        constexpr double weight = 180.5;
        const std::string arg0( argv[0] );
        ```

3. <strong>Constant class member variables</strong>: must be defined in all constructors, C++11 allows default values defined in the class declaration in *.h

4. <strong>Const keyword in functions</strong>: use const in class _member_ functions that don't change the state of an object it belongs to or its members. ```const``` is always assigned _after_ the function arguments, never use ```const``` for the returning type of any (member and non-member) function (before function name and arguments). It is meaningless as ```const``` is established when calling that function. 

    * _Don't_
      ```cpp    
      class Foo
      {
          //issues compiler warnings
          const double GetHeight( );
      ```

    * _Do_
      ```cpp    
      class Foo
      {      
          //GetHeight doesn't modify class members
          double GetHeight( ) const;

      ...
      const double height = myFoo.GetHeight();
      ```

5. <strong>Constant function arguments</strong>: use ``const`` if the state of the argument is not changed inside that function. This is independent if the passed variable is non-const.

* Example for WriteFoo declaration:
      ```cpp
      double foo = GetFoo( );
      WriteFoo( foo );
      ```

    * _Don't_
      ```cpp
      void WriteFoo( double foo );  
      ```

    * _Do_
      ```cpp
      void WriteFoo( const double foo );  
      ```