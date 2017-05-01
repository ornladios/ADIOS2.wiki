<ol><li><strong>Bare pointers:</strong> Avoid bare pointers (*p) at all cost for memory management with  new  and  delete. Prefer objects, references to objects, smart pointers:  unique_ptr,  shared_ptr , and the standard template library (STL) containers (<em>e.g.</em>  std::vector ,  std::map ,  std::queue ) when corresponding. Also, use smart pointers for polymorphism and/or to allow nullptr as a valid state (<em>e.g.</em> waiting for message). Exception: in interactions or wrapper to C libraries functions (<em>e.g.</em> compression).<ul><li><code>Don't</code> <ul><li><pre style="border: 0;"><code>  double  *variable =  new double [Nx]; </code></pre> </li></ul></li><li><code>Do</code> <ul><li><pre style="border: 0;"><code>  std::vector  &lt;  double  &gt; variable( Nx ); </code></pre></li></ul></li></ul></li>

<li><strong>Bare Pointers in STL containers:</strong> Avoid storing allocated (with new) bare pointers in STL containers, they must be deallocated manually if so (with delete). The STL is already taking care of the object memory. Bare pointers used as references (not managing memory) are acceptable.
<ul><li><code>Don't</code>  <ul><li><pre style="border: 0;"><code> 
// shouldn't be used in the first place  
  double  * foo =  new double [100];  
// foo needs delete, vector won't deallocate content  
 std::vector &lt;  double*  &gt; variable { foo };    
</code></pre> </li></ul></li></ul></li>

<li><strong>std::move:</strong> C++11 contains overloaded functions that automatically identify an object's move constructor (&amp;&amp;) (<em>e.g.</em> STL containers, std::string). Only use std::move explicitly when it is not clear if the copy (&amp;) or move constructor (&amp;&amp;) will be invoked (<em>e.g.</em> large custom objects moved to a container, in that case prefer emplace_back). </li>

<li><strong>Use RAII:</strong> resource allocation is initialization. Constructors must allocate, while destructors will take care of all object deallocations and system resources (<em>e.g.</em> file, shared memory). Fine tuning memory should be used only if it causes a big impact (<em>e.g.</em> large data). STL containers and smart pointers are RAII complaint. If a class only contains RAII members destructors should be empty.</li></ol>