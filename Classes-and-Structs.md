1. <strong>Class naming:</strong> always start with an upper case letter, example: ```ADIOS, Transform, Transport```.    
    * _Don't_
      ```cpp
      class filedescriptor :  public transport
      { ...
      ```
    * _Do_
      ```cpp
      class FileDescriptor :  public Transport
      { ...
      ```
2. <strong>Class members naming</strong> member variables: use hungarian notation ```m_``` prefix followed an upper case letter: m_XMLConfig, m_Shape.  This method enables easy autocomplete of members in many editors as it's encouraged by the clang-format. Member functions will have the same rules as regular functions (<em>e.g.</em> start with an upper case letter). 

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

3. <strong>Structs:</strong> reserve structs for public member variables only, Structs should not have member functions, derived classes (inheritance), or private members. Structs will be initialized with an upper case letter and member variables won't use hungarian notation (```m_```) as in classes. 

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
      }
      ```
    * _Don't_
      ```cpp
      struct Attribute
      { 
          std::string Name;
          std::string Type;
          std::string Value;
      }
      ```

4. <strong>Single header (*.h) and source (*.cpp) file per class</strong>: Example: class Transport must have Transport.h and Transport.cpp only, do not define several classes in the same file. Define structs in single header file, ( _e.g._ Attribute in Attribute.h ).
Exceptions:
    * Templates
    * Nested structs (only used a few times)
    * ```enum``` class   