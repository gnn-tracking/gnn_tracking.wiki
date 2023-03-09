# Batch 

> **Warning**
> Being able to run over one epoch with a certain batch size is not enough, as we have a broad distribution of graph sizes:

<details><summary>Histograms of sizes</summary>
![image](https://user-images.githubusercontent.com/13602468/196554869-9d2af18c-95ea-4c4d-b52b-f79d74c84ba4.png)

Size in MB of single graph on disk.

Luckily, the distribution gets narrower if we sum the memory requirements of multiple graphs (here: 25):

![image](https://user-images.githubusercontent.com/13602468/196555405-1d1f0d3a-de77-4b26-afca-d441fc124024.png)

So for a batch size of ~20, having 30% room should be sufficient.
</details>


* No truth cuts & before we started skipping OOM experiments: Maximum supported batch size on `della` with an 80GB GPU seems to be: 20 (definite failures observed for `>= 21`).
* For EC with pt > 0.4 and batch size 30, we already get 70% GPU eff.
* For EC with pt > 0.4 and batch size 50, we already get 99% GPU eff and use ~56GB GPU memory


# Data loader Parallelization

Simply use 12 cores, because we are limited by GPUs anyway.