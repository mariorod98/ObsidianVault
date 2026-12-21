---
created: 2026-12-21
last updated: 2026-12-21
tags: 
- state/seedling
up: 
---

# Silhouette Score

The silhouette score computes the *compactness* of a cluster, where higher is better, with a perfect score of 1. It compares two metrics: **cohesion**, how similar an observation is to its own cluster; and **separation**, how different it is to other clusters. The score is computed by the following formula:
$$Silhouette=\frac{b_i - a_i}{max(a_i,b_i)}$$

Where:
- $b_i$ denotes the nearest-cluster distance: the average distance between the data point and all points in the nearest neighbouring cluster (the next best alternative).
- $a_i$ denotes the intra-cluster distance: the average distance between the datapoint and all other datapoints in the same cluster.

The score is computed for each data point and the range of the score is \[-1,1]. A score close to -1 indicates that the point is likely assigned to the wrong cluster. A score close to 1 indicate that the point is well-matched to its cluster and far from the next best cluster. If the score is around 0, the point is near cluster boundaries or cluster overlap.

The **Average Silhouette Score** can be used as a global measure of the success of the clustering. It is computing by averaging the Silhouette Score of each datapoint with the total number of data points.

Notice that ==this score only measures the geometry of the clusters==. It does not provide any measurement of the meaning of the clusters or how well they represent the objective of an analysis.

The main drawback of this score is that the *compactness* it measures doesn´t apply well to complex shapes.

Also, with high dimensionality of data, it becomes difficult to achieve high silhouette values because of the [[Curse of dimensionality]], as the distances become more similar.

![[Pasted image 20261221111841.png]]

## References

## Related notes