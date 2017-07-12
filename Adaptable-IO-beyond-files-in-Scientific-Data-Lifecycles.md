Exascale computing, Big Data, Internet of Things (IoT), Burst Buffers, High Bandwidth Memory (HBM), Remote Direct Memory Access (RDMA)...all these novel terms and technologies have one thing in common: Data Management at large scales has become more relevant when making informed decisions.

The goal of ADIOS2 is to provide an **adaptable**, **scalable**, and **unified** framework to aid scientific applications in their data transfer needs going beyond file input/output (IO) storage. As shown in the figure, there are many data management challenges in the scientific data life cycle beyond file I/O that ADIOS2 aspires to address <a href="http://tinypic.com?ref=2h5k38w" target="_blank"><img src="http://i65.tinypic.com/2h5k38w.png" border="0" alt="Image and video hosting by TinyPic"></a>

We want to create a framework to provide:

* Custom application management of massive data sets from generation, analysis, movement, to short-term and long-term storage. 
* Self-describing data in binary-packed (BP) format for quick information extraction
* Ability to separate and extract relevant information from large data sets for better decision making
* Ability to make near real-time decisions based on in-transit or in-situ analytics 
* Expand to other transport mechanisms: Wide-Area-Network (WAN), Remote Direct Memory Access (ibverbs, NVLink, etc.), Shared-Memory
* Exploit new memory hierarchy and scalability in novel hardware architectures: HBM, Burst Buffers, many-cores, etc.

This alpha release introduces the ADIOS2 architecture and a single, unified Write interface that allows users the flexibility to reuse or create solutions to their IO needs. Future plans include supporting all the ADIOS 1.x capabilities, reworking the Read API, and adding new research methods to satisfy and improve data management needs at scale.