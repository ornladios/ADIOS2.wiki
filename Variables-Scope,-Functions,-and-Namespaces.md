<ol><li><strong>Local scope variables and function arguments:</strong> first letter must be lower case.<ul><li><pre style="border :0"><code> int  <strong>rank</strong>  = 0;</code></pre></li><li><pre style="border :0"><code> double  <strong>length</strong> = 10.5;</code></pre></li></ul></li><li>

<strong>Variable declaration:</strong> declare variables right when they are needed, not at the beginning (<em>e.g.</em> avoid Fortran style). <ul><li><code>Don't</code><ul><li><pre style="border :0"><code>int  rank;
  // ...Many lines of code  
rank = SomeIntFunction( );
</code></pre></li></ul></li><li><code>Do</code><ul><li><pre style="border :0"><code> int  rank = SomeIntFunction( );</code></pre></li></ul></li></ul></li><li>

<strong>Functions:</strong> start with an upper case letter.<ul><li><pre style="border :0"><code>void  <strong>Transform</strong>( int  myNumber );</code></pre></li><li><pre style="border :0"><code>std::string  <strong>GetStreamName</strong>( const Stream &amp; stream );</code></pre></li></ul></li><li>

<strong>Lambda functions:</strong> use hungarian notation with prefix <strong>lf_</strong> in the function name:<ul><li><pre style="border :0"><code>auto  <strong>lf_SetValue</strong> = [ ]( const double  value )
{
...
};
</code></pre> </li></ul></li><li>

<strong>adios namespace:</strong> all code must be enclosed in the namespace adios.<ul><li><code>Don't</code><ul><li><pre style="border :0"><code>class  Derived :  public  Base 
{ 
...
};
</code></pre></li></ul></li><li><code>Do</code><ul><li><pre style="border :0"><code>namespace adios 
{
  
class  Derived :  public  Base 
{ 
...
};

}   // end namespace adios  
</code></pre></li></ul></li></ul></li><li>

<strong>using namespace:</strong> avoid the &quot; using namespace  foo&quot; clause, instead use the namespace explicitly. This prevents name conflict and allows identifying the function/variable source. Use the namespace adios in all developed code.<ul><li>Exception: fixed size integers in ADIOSTypes.h (<em>e.g.</em>  uint_64_t  ), no need for the namespace std::</li><li><code>Don't</code><ul><li><pre style="border :0"><code>using namespace  std;
...
 cout  &lt;&lt; &quot;My message here\n&quot;;</code></pre></li></ul></li><li><code>Do</code><ul><li><pre style="border :0"><code>std:: cout  &lt;&lt; &quot;My message here\n&quot;;</code></pre></li></ul></li></ul></li><li> <strong>auto</strong>  <strong>keyword</strong>: it must not interfere with understanding the logic of the code (don't abuse its use). <ul><li><code>Don't</code>: replace primitive or STL types<ul><li><pre style="border :0"><code> // not obvious, could be short, int, unsigned int  
 auto  rank = 1;  
  
 //not obvious, could be float or double   
 auto  height = 2.5;  
    
 // not obvious, type of m_Weights not known  
 auto &amp; weights = myClass.m_Weights;  
</code></pre></li></ul></li><li><code>Do</code>: use primitive or STL types for clarity, rules for  const  and references &amp; apply. Use  auto  for iterators.<ul><li><pre style="border :0"><code>const unsigned int  rank = 1;  
  
 double  height = 2.5;  
  
 std::vector&lt;double&gt; &amp; weights = myClass.m_Weights;  
    
 // OK, the STL find function returns an iterator    
 auto  itMap = myMap.find(&quot;myName&quot;); 
</code></pre></li></ul></li></ul></li><li>

<strong>Passing variables:</strong> Always pass by value primitives ( const int ,  double  ), short  std::string  (&lt;= 15 characters), and STL iterators if a copy is needed. The latter doesn't apply when the original value needs to be changed beyond the scope of a function. For larger objects, pass by reference (  ADIOS <strong>&amp;</strong> adios,  std::vector &lt; std::string &gt;<strong>&amp;</strong> names ). These rules also apply to the  auto  keyword.</li></ol>