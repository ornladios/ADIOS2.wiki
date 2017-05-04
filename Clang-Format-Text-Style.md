<ol><li><strong>Clang-format:</strong> ADIOS2 uses the clang-format tool to automatically enforce source code style and formatting rules. There are various ways to integrate the clang-format tool into your IDE / Code Editor depending on if you use Emacs, Vim, Eclipse, KDevelop, Microsoft Visual Studio, etc. that are a bit outside the scope of this document but a quick google search for &quot;integrate clang-format&quot; should point you in the right direction. Main points:
<ul><li>Lines no longer than 80 characters.</li>
    <li>Always use braces { and }, even for 1 line <code>if</code> blocks.</li>
    <li>Use 4 spaces for indentation.</li><li>However, you can always reformat the code manually by running:</li>
    <li><pre style="border: 0;"><code>clang-format -i <a class="tc-tiddlylink tc-tiddlylink-missing" href="#SourceFile">SourceFile</a>.cpp <a class="tc-tiddlylink tc-tiddlylink-missing" href="#SourceFile">SourceFile</a>.h</code></pre></li></ul></li>

<li><strong>Naming:</strong> Use meaningful English words, well-known acronyms (MPI, XML, CFD, GMRES, etc.), or well-known short names (Config, Comm, 2D, 3D).
    <ul>
    <li>Examples: <strong>timeInitial</strong> instead of <strong>tIni</strong>, or <strong>work</strong> instead    of <strong>wrk</strong></li>
    <li>One Exception: when redefining long types with the keyword  using  some mnemonics and short names is allowed, always document scope. </li>
    <li> Code 
         ```cpp  
         // local 2D Vector of doubles  
         using std::vector<std::vector<double>> = vDouble2D;
         ```
   </li>
   </ul>

<li><strong>Avoid underscores:</strong> adds unnecessary length to the variable name, especially when combined with STL container types, and could conflict with name mangling. Reserve it for prefix of special cases (see class members and lambda functions). Use upper case letters instead.<ul><li><code>Don't</code><pre style="border: 0;"><code>     std::vector &lt;  std::vector &lt; &lt;  double  &gt; &gt; <strong>this_is_my_very_very_long_two_dimensional_vector_name;</strong> </code></pre></li><li><code>Do</code>   <pre style="border: 0;"><code>     std::vector &lt;  std::vector &lt; &lt;  double  &gt; &gt; <strong>thisIsMyVeryVeryLongTwoDimensionalVectorName;</strong> </code></pre></li></ul></li><li>

<strong>Using and typedef keywords:</strong> Prefer the keyword  using  over  typedef  for readability. Only rename very long complex or custom types, do not rename standard types ( int ,  double ,  std::vector ). Prefer including ADIOSTypes.h as it contains fixed types in the std:: namespace  uint8_t, uint64_t . 
    <ul>
    <li>
    ```cpp   
    typedef std::vector<std::vector<std::map<std::string, double>>> MapIn2DVector; 
    ```
    </li>
    <li>
    ```cpp   
    using std::vector<std::vector<std::map<std::string, double>>> = MapIn2DVector; 
    ```
    </li>

<li><code>Do</code>    <ul><li><pre style="border: 0;"><code>  using    std::vector  &lt;  std::vector  &lt;  std::map  &lt;  std::string , double  &gt; &gt; &gt; = <strong>MapIn2DVector;</strong> </code></pre></li></ul></li></ul></li></ol>