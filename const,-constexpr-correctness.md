<p><strong>Always use  const or  constexpr  (compile-time const) when possible. </strong> Const/constexpr  to the compiler and makes the code more clear to the developers as they express behavior and intention.</p><ol><li>Variables: read-only, value is not expected to change during the scope of the variable and must be defined.

<ul><li><code>Don't</code><ul><li><pre style="border: 0;"><code> const double  height;</code></pre></li><li><pre style="border: 0;"><code> double  weight = 180.5; // use constexpr double weight = 180.5; </code></pre></li><li><pre style="border: 0;"><code> std::string  arg0 =  std::string ( argv[0] );</code></pre></li></ul></li><li><code>Do</code><ul><li><pre style="border: 0;"><code> const double  height = 12 * feet + inches;</code></pre></li><li><pre style="border: 0;"><code> constexpr double  weight = 180.5;</code></pre></li><li><pre style="border: 0;"><code> const std::string  arg0{  std::string ( argv[0] ) };</code></pre></li></ul></li></ul></li>

<li>Class member variables: must be known at creation time. They disable empty constructors unless a default value is specified.</li>

<li>Class member functions after arguments: don't change the state of an Object or its members </li><li>Do not use  const  in the returning type of a function. It is meaningless as  const  is established when calling that function. <ul><li><code>Don't</code><ul><li><pre style="border: 0;"><code>const double  GetHeight( );</code></pre></li></ul></li><li><code>Do</code><ul><li><pre style="border: 0;"><code>double  GetHeight( );
...
const double   height = GetHeight();
</code></pre></li></ul></li></ul></li>

<li>Use const in function arguments passed by value or references if the state of the argument is not changed inside that function. It doesn't matter if the original variable is non-const.<ul><li><code>Example:</code><ul><li><pre style="border: 0;"><code> double  foo = F();
WriteFoo( foo );   // from <strong>WriteFoo( const double foo );</strong> not <strong>WriteFoo( double foo );</strong>  
</code></pre></li></ul></li></ul></li></ol>