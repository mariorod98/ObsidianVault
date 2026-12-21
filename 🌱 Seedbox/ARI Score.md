---
created: 2026-12-20
last updated: 2026-12-20
tags: 
- state/seedling
- on/machine_learning
- on/math/statistics
up: 
---

# ARI Score

TODO READ
[Client Challenge](https://link.springer.com/article/10.1007/s11634-022-00491-w)

## Rand Index
The **Rand Index** is a similarity measure between two clusterings. It compares all pairs of elements and counts how often the two clusterings agree: either both place a pair in the same cluster or in different clusters. This index has a value between 0 and 1, with 0 indicating that the two clusterings do not agree on any pair of points and 1 indicating they are the exact same clustering. The index is computed as:

$$R = \frac{a+b}{\binom{n}{2}}$$
Where:
- $a$ denotes the count of element pairs that belong to the same cluster in both clusterings.
- $b$ denotes the number of element pairs that are assigned different clusters in both clusterings.
- $n$ denotes the total number of elements
- $\binom{n}{2}$ denotes the total count of element pairs in the dataset. In other words, the number of all possible unordered pairs.

It can also be computed as a measure of the percentage of correct decisions made by the algorithm with the following formula:
$$R=\frac{TP+TN}{TP+FP+FN+TN}$$

## Adjusted Rand Index
The Adjusted Rand Index (**ARI**) is the corrected-for-chance version of the Rand Index. It is used in clustering analysis to assess how well the clusters produced by different methods or algorithms agree with each other or with a reference clustering (*ground truth*).

It computes the Rand Index while taking into account the expected similarity between two random clusterings of the same data. The formula is:
$$ARI=\frac{R-E}{Max(R)-E}$$
Where:
- R denotes the Rand Index.
- E denotes the expected value of the Rand Index for random clusters.
- Max(R) depicts the maximum achievable value of the Rand Index (always 1).

The resulting ARI value ranges from -1 (completely opposite clusters) to 1 (identical cluster), with0 indicating agreement no better than random.

==The ARI score is only useful when a clustering can be compared with a ground truth.==

## References

- [Rand-Index in Machine Learning - GeeksforGeeks](https://www.geeksforgeeks.org/machine-learning/rand-index-in-machine-learning/)

## Related notes