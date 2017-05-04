1. <strong>Debug mode:</strong> Exceptions thrown by the code (no by STL functions) must be inside a debug mode condition set in the ADIOS class constructor. Applications are encourages to turn these on when integrating with ADIOS2.

2. <strong>Throw C++ standard exceptions:</strong> do not throw integers. This is helpful as it allows handling of different exception types in different ways. 

    * _Don't_ 
      ```cpp 
      throw 1;
      ```

    * _Do_ 
      ```cpp 
      throw std::invalid_argument ( "ERROR: variable + variableName + "was not   
                                     previously declared, in call to Write;" );
      ```


3. <strong>Document exceptions:</strong> All error exceptions must start with &quot;ERROR: &quot;.  Use informative and precise messages to help the user identify and fix the issue.

    * _Don't_
      ```cpp 
      throw std::invalid_argument( "ERROR: invalid input for bzip2_blockSize100K" );
      ```
    * _Do_
      ```cpp 
      throw std::invalid_argument( "ERROR: bzip2_blockSize100K parameters 
                                    must be between 0 and 9,  
                                    in call to AddTransform"  );
      ```

