---
created: 2026-12-06
last updated: 2026-12-06
tags:
- state/seedling
- on/machine_learning
up: "[[Preprocessing]]"
---

# Discretization

Discretization (or *binning*) is the process through which a continuous variables is transformed into a discrete variable. The range of the variable is split into $n$ bins and each data point is assigned to one bin.

## Ways of binning the space
There are several heuristics to determine how the feature space should be discretized:
- Equal width binning.
- Equal frequency binning.
- Clustering.

## When to discretize
- For [[Decision Tree]], binning is generally not beneficial,as the models can learn to split up the data anywhere. They learn whatever binning is most useful for predicting on the data.
- Linear models can benefit from it if the particular dataset is very large and high-dimensional, but some features have nonlinear relations with the output.

## Examples
With `scikit-learn`, you can use the `KBinsDiscretizer`.
- The parameter `encode` defines the output of the discretizer. `onehot-dense` to output a [[One-Hot-Encoding]] array. `ordinal` to output an integer that represents the value of the bin.
- The parameter `strategy` defines how to compute the width of the bins: `uniform`, `quantile`, `kmeans`.

```python
from sklearn.preprocessing import KBinsDiscretizer

kb = KBinsDiscretizer(n_bins=10, strategy='uniform')
kb.fit(X)
X_binned = kb.transform(X)
```


An example on how the different strategies affect the output can be seen at [Demonstrating the different strategies of KBinsDiscretizer — scikit-learn 1.9.1 documentation](https://scikit-learn.org/stable/auto_examples/preprocessing/plot_discretization_strategies.html#sphx-glr-auto-examples-preprocessing-plot-discretization-strategies-py)-

## References

Introducción a la limpieza y análisis de los datos (Tipología y ciclo de vida del dato, UOC).

[Introduction to Machine Learning with Python - A Guide for Data Scientists](app://obsidian.md/Introduction%20to%20Machine%20Learning%20with%20Python%20-%20A%20Guide%20for%20Data%20Scientists)

[KBinsDiscretizer — scikit-learn 1.9.1 documentation](https://scikit-learn.org/stable/modules/generated/sklearn.preprocessing.KBinsDiscretizer.html)


## Related notes