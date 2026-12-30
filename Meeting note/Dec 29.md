put Penn first
put both Nvidia and Penn to both paper


Apply internship for Nvidia,
把CV给Vincent，let Vincent import the CV first for me to apply


- [x] lossy paramater update
only A and D be useful; do not need mathematically, an intutive argument first;
the entire project has two pieces;

one is scaling method; this needs to be intutive and elegant and clean;

one page teaching people how GPU work;
another page analyzing each scaling dimensions; 
CPU, both raw speed and parallelism
memory (l2cache, main memory, shared memory), memory bandwidth, networking, latency, SM,

cut it down, put into several categories, and talk about what is gonna happening, speed vs bandwidth, compute vs network (maybe just data loading between SMEM and HBM)

in other way, split into tasks, data loading, dense layer, sparse layer, attn, FFN etc
tianqi chen / tri dao has some great blogs about performance analysis ( a simple page)

without intutive understanding, nobody gona buy it, it is too easy to do cherry pick;

I could also look at what it is doing, what optimizations are doing, and try to quantify them or categorize them; what type of optimizations they are actually doing; for most of the time, for specific optimization, I could do the correct scaling down

at the end of the second page of discussion of scaling, talk about we only need the relative speedup by only using emprical eval

give a inital setup for different workloads, like different part of the LLM; MIMD 


the other is end2end evaluation, run kernelbench and get 2x faster somehting like that; that is pure emprical, how a lot of speedup


please use english to interact with AI
change the things ICLR people mentioned;
put both Nvidia and Penn into the fullstackarena paper