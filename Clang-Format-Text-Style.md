1. <strong>Clang-format:</strong> ADIOS2 uses the clang-format tool to automatically enforce source code style and formatting rules. There are various ways to integrate the clang-format tool into your IDE / Code Editor depending on if you use Emacs, Vim, Eclipse, KDevelop, Microsoft Visual Studio, etc. that are a bit outside the scope of this document but a quick google search for &quot;integrate clang-format&quot; should point you in the right direction. Main points:
    * Lines no longer than 80 characters.
    * Always use braces { and }, even for 1 line <code>if</code> blocks.
        * _Don't_
            ```cpp  
            if( number != 1 )
                number = 1;
            ```
        * _Do_
            ```cpp  
            if( number != 1 )
            {
                number = 1;
            } 
            ```
    * Use 4 spaces for indentation.</li><li>However, you can always reformat the code manually by running:
        ```  
        clang-format -i SourceFile.cpp SourceFile.h
        ```

2. <strong>Naming:</strong> Use meaningful English words, well-known acronyms (MPI, XML, CFD, GMRES, etc.), or well-known short names (Config, Comm, 2D, 3D).
    
    * Examples: <strong>initialTime</strong> instead of <strong>tIni</strong> , or <strong>work</strong> instead of <strong>wrk</strong>

    * One Exception: when redefining long types with the <strong>using</strong> keyword reasonable mnemonics and short names are allowed, always document scope.

        ```cpp  
        // local 2D Vector of doubles  
        using std::vector<std::vector<double>> = vDouble2D;
        ```

3. <strong>Avoid underscores:</strong> adds unnecessary length. Reserve it for prefixes of special cases (see class members and lambda functions). Use upper case letters instead.
    
    * _Don't_

      ```cpp
      std::vector<std::vector<<double>> this_is_my_very_very_long_two_dimensional_vector_name;
      ```  

    * _Do_  

      ```cpp
      std::vector<std::vector<<double>> thisIsMyVeryVeryLongTwoDimensionalVectorName;
      ``` 

4. <strong>Using and typedef keywords:</strong> Prefer the keyword <strong>using</strong> over <strong>typedef</strong> for readability. Only rename very long complex or custom types, do not rename standard types (```int, double, std::vector<double>```). Prefer including ADIOSTypes.h as it contains fixed types in the std:: namespace (_e.g._ ```uint8_t, uint64_t``` ). 

    * _Don't_

      ```cpp   
      typedef std::vector<std::vector<std::map<std::string, double>>> MapIn2DVector; 
      ```
    
    * _Do_  

      ```cpp   
      using std::vector<std::vector<std::map<std::string, double>>> = MapIn2DVector; 
      ```