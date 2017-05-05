1. **Class naming:** use _PascalCase_, also known as _UpperCamelCase_, for class naming: ``ADIOS``, ``Transform``, ``Transport``.    
    * _Don't_
      ```cpp
      class filedescriptor :  public transport
      { ...
      ```
      or
      ```cpp
      class file_descriptor :  public transport
      { ...
      ```
    * _Do_
      ```cpp
      class FileDescriptor :  public Transport
      { ...
      ```
1. **Class members naming:** Continue to use _PascalCase_ for all class members, function and data, however adding an additional ``m_`` prefix to denote data members: ``m_XMLConfig``, ``m_Shape``, etc.  This method enables easy autocomplete of members in many editors as it's encouraged by the clang-format.

    * _Don't_
      ```cpp
      class Transport
      { 
      public: 
         std::string Name;
      ```
    * _Do_
      ```cpp
      class Transport
      { 
      public: 
          std::string m_Name;
      ```

1. **Structs:** reserve structs for public member variables only, structs should not have member functions, derived classes (inheritance), or private members. Structs will using the the same naming convention as Classes, without the `m_` prefix on data members.

    * _Don't_
      ```cpp
      struct Attribute
      { 
      public: 
          std::string  m_Name;
          std::string  m_Type;
          std::string  m_Value;
          // Use a class instead
          void SetName( const std::string name );
      };
      ```
    * _Do_
      ```cpp
      struct Attribute
      { 
          std::string Name;
          std::string Type;
          std::string Value;
      };
      ```

1. **Single header (*.h) and source (*.cpp) file per class**: Example: class Transport must have ``Transport.h`` and ``Transport.cpp`` only; do not define several classes in the same file. Define structs in single header file, ( _e.g._ Attribute in Attribute.h ).
Exceptions:
    * Templates
    * Nested structs (only used a few times)
    * ``enum`` class