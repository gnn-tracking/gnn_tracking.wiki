# Batch 

> **Warning**
> Being able to run over one epoch with a certain batch size is not enough, as we have a broad distribution of graph sizes:

![image](https://user-images.githubusercontent.com/13602468/196554869-9d2af18c-95ea-4c4d-b52b-f79d74c84ba4.png)

Size in MB of single graph.

Luckily, the distribution gets narrower if we sum the memory requirements of multiple graphs (here: 25):

![image](https://user-images.githubusercontent.com/13602468/196555405-1d1f0d3a-de77-4b26-afca-d441fc124024.png)

So for a batch size of ~20, having 30% room should be sufficient.

Maximum supported batch size on `della` seems to be: 22 (definite failures observed for `>= 23`). 22 run for several epochs.

# Data loader Parallelization

Simply use 6 cores, because we are limited by GPUs anyway.