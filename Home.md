Welcome to the LONs-Numerical wiki!

FAQ

1. What’s the difference between BasinHoppingIter.py and BasinHoppingSampling.py? 
One is used for the analysis of convergence and the other for generating the LON data.
 
2. What’s the difference between iters, runs, and cycles?
Iters are the number of iterations/generations one run of the algorithm has. A run is a complete round of execution. Thus, the total number of iterations is run X tiers. Cycles are the same as runs.
 
3. What is the factor? 
The factor is a value that multiplies the beta parameter to get the step size. You can set it to different values you don’t want to have linear variations of the step size given beta.
 
4. Is hashing necessary? 
To guarantee that the locations are unique. This is a programming decision necessary to create the LON graphs. It shouldn't affect how you use the code.
 
5. Can you give me a simple explanation of the difference between a LON and a CMLON? A CMLON is a compressed LON. If there are many different locations with the same fitness values, we can group them in a node instead of having many different nodes.
 
6. How does FilterData.cpp work? How does it detect funnels etc.?
The filterData.cpp finds repeated nodes and compresses them. What calculates the number of funnels is the GraphicMetrics.R file. The number of funnels is decided by the number of nodes that have no output edge, that is, a node that is found but the algorithm can’t leave.
 
7. I will need to run my simulations, which are the equivalent of a function call to get a fitness value. What should I do? 
You can run this code on your cluster w/ the right modifications. See the GitHub code.
 
8. What are the initialisation states (uni, lhs) used? 
Uniform or Latin Hyper Cube. Use the former.

9. The results in the convergence folder don’t seem to be used by anything.
The results of the convergence folder are for the user analysis and interpretation of the convergence of the algorithm. 
