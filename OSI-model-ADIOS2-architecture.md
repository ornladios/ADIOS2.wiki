# Open Systems Interconnect (OSI) model references:  

  * [ISO standard](https://www.iso.org/standard/20269.html)
  * [Microsoft](https://support.microsoft.com/en-us/help/103884/the-osi-model-s-seven-layers-defined-and-functions-explained)  
  * [Cisco](https://www.cisco.com/cpress/cc/td/cpress/fund/ith/ith01gb.htm)  
  * [Oracle](https://docs.oracle.com/cd/E18283_01/network.112/e10836/layers.htm)
  * [IEEE 1983 paper](http://ieeexplore.ieee.org/document/1457043/)
  
![](https://alln-extcloud-storage.cisco.com/ciscoblogs/osi-550x425.gif)

Original source: [Cisco](https://blogs.cisco.com/cloud/an-osi-model-for-cloud)


# ADIOS2 architecture proposed amendments:
```
adios2
│   
│
└───public (replace core)
│   
└───private
    │   
    └─── engine
    │   
    └─── transform
```
