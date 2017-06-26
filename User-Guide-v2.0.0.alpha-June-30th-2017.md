# Contents

1. Introduction  
    1.1 ADIOS2 in a Nutshell    
    1.2 Adaptable I/O beyond files: WAN, RDMA, Staging    
    1.3 Hello Write Example  

2. CMake Compilation and Installation  

3. ADIOS2 Core Classes  
    3.1 ADIOS Class  
      3.1.1 ADIOS Static Constructor  
      3.1.2 ADIOS XML Config File Constructor  
    3.2 IO Class 
    3.3 Variable Class  
    3.4 Engine Class
    3.5 Transform Class   

4. ADIOS2 Write API   
    4.1. Engine IO Parameters or "Knobs"    
      4.1.1. BPFileWriter  
      4.1.2. ADIOS1Writer  
      4.1.3. HDF5  
      4.1.4. DataMan WAN  
    
    4.2. IO Transport Parameters or "Knobs"    
      4.2.1 File  
      4.2.2 WAN  

5. ADIOS2 Read API    

6. Language Bindings  
    6.1. Python