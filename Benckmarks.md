**Note:** The following was benchmarked on the world bank data

It can be observed that Intel's DAAL is almost 10x faster than Scikit-learn (for K-Means), for a varying range of cluster values. Moreover, parallelization (here all 4 available CPU cores were used) provides another 2-3x speed up to either of these implementations. 

![benchmark](https://user-images.githubusercontent.com/19644085/84695513-e9836600-af18-11ea-8540-042a24019165.png)
