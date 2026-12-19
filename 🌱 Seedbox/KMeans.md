---
created: 2026-12-19
last updated: 2026-12-19
tags:
  - state/seedling
  - on/machine_learning/algorithms
up: "[[Clustering]]"
---

# K-Means

*k*-means clustering is a very simple [[Clustering]] algorithm. It tries to find **cluster centers** that are representative of certain regions of data.

The algorithm follows an iterative process with two steps:
1. First it assigns each data point to the closest cluster center.
2. Then it computes the cluster center as the mean of every data point in the cluster.

The algorithm finishes when it reaches a state of equilibrium (no data point changes cluster) or after a fixed number of iterations.


The main benefits of using K-Means are:
- It is a very simple and fast algorithm. It escales easily to large datasets.

The main drawbacks are:
- It relies on random initialisation, so the output depends on a random seed.
- You have to specify a priori the number of clusters to generate.
- Because each cluster is only defined by its center, the cluster shape must be a convex shape. ==The algorithm can only capture relatively simple shapes==. 
- k-means assumes that all clusters have the same "diameter", the boundary is always drawn in the middle between the cluster centers. This also means that all directions are equally important for each cluster.

## When to use it?

## Algorithm
```
```

## Examples


## References

- [[Introduction to Machine Learning with Python - A Guide for Data Scientists]]

## Related notes