### Scikit-learn's implementation of K-Means

![sklearn](https://user-images.githubusercontent.com/19644085/84623705-d7201280-aead-11ea-87aa-4def264280a7.png)

### Intel-backed DAAL's implementation of K-means

![daal](https://user-images.githubusercontent.com/19644085/84623721-dedfb700-aead-11ea-8f0e-6ee3bea3cdf4.png)

### Further speed-up achieved by parallelizing the iterative execution of K-Means over all the available CPU cores (using DAAL's implementation)

![multiprocessing_speedup](https://user-images.githubusercontent.com/19644085/84631225-08530f80-aebb-11ea-9759-cf2d3e67a3c5.png)

**Note:** Benchmarked on the world bank data