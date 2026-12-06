---
created: 2026-12-05
last updated: 2026-12-05
---

up::
tags:: #state/seedling

# One-Hot-Encoding

This preprocessing technique is used to transform [[nominal categorical variables]] into a representation for algorithms that need mathematical input (for example, [[linear regression]]).

It consists of creating as many new boolean features as categories are in the variable. Each feature will represent one of those categories and it will be set to 1 if the observation belongs to that category, or to 0 if it does't. ==Exactly one of the features will be 1 for each data point==.

## Examples

In [[🐍 Python]], a variable can be transformed with One-Hot-Encoding either using `scikit-learn` or `pandas`.

```python
# in pandas, we use the method get_dummies. It will retrieve the dummies of all categorical variables in the DataFrame
X_dummies = pd.get_dummies(X)
X = pd.concat([X, X_dummies], axis=1)
```

```python
encoder = OneHotEncoder(handle_unknown="ignore", sparse_output=False)
encoder.fit(X)
```

## References

[[Introduction to Machine Learning with Python - A Guide for Data Scientists]]

## Related notes