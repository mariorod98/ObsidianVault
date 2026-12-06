---
created: 2026-12-06
last updated: 2026-12-06
tags:
- state/seedling
- on/machine_learning
up: 
---

# Bootstrap sampling
A bootstrap sample is a technique that, for a dataset $D$ with $n$ samples, it will generate a set $D'$ of size $n$ by sampling with replacement data points of $D$. The result will be a set of the same size as the original but with some data points missing (approximately a third) and some repeated.

TODO why is this used?


## Examples
To create a bootstrap sample in python, you can use `scikit-learn` method `resample`

```python
from sklearn.utils import resample

X_boot, y_boot = resample(X, y, replace=True, n_samples=len(X), random_state=42)
```

## References

[[Introduction to Machine Learning with Python - A Guide for Data Scientists]]

## Related notes
[[Random Forest]]