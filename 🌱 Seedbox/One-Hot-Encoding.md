---
created: 2026-12-05
last updated: 2026-12-05
tags:
- state/seedling
- on/machine_learning/preprocessing
up: "[[Preprocessing]]"
---

up::
tags:: #state/seedling

# One-Hot-Encoding

This preprocessing technique is used to transform [[nominal categorical variables]] into a representation for algorithms that need mathematical input (for example, [[linear regression]]).

It consists of creating as many new boolean features as categories are in the variable. Each feature will represent one of those categories and it will be set to 1 if the observation belongs to that category, or to 0 if it does't. ==Exactly one of the features will be 1 for each data point==.

## Examples

In [[🐍 Python]], a variable can be transformed with One-Hot-Encoding either using `scikit-learn` or `pandas`.

### With pandas

> [!warning]
> `get_dummies` treats all numerical variables as continuous features. If there is a categorical variable encoded as integers, it has to be transformed before calling the function.

```python
# It will retrieve the dummies of all categorical variables in the DataFrame.
# It treats all numerical variables as non categorical.
X_dummies = pd.get_dummies(X)
X = pd.concat([X, X_dummies], axis=1)
```

### With scikit-learn

> [!warning]
> `OneHotEncoder` assumes all variables passed are categorical. You should use a [[ColumnTransformer]] to apply specific transformations to each variable.
```python
from sklearn.compose import ColumnTransformer
from sklearn.preprocessing import StandardScaler, OneHotEncoder

# we specify the numeric variables and that we want to scale them
# we also specify the categorical variables and the OneHotEncoder transformation
ct = ColumnTransformer(
    [("scaling", StandardScaler(), ['age', 'hours-per-week']),
     ("onehot", OneHotEncoder(sparse=False),
     ['workclass', 'education', 'gender', 'occupation'])])
     
ct.fit(X_train)
X_train_trans = ct.transform(X_train)
```

## References

[[Introduction to Machine Learning with Python - A Guide for Data Scientists]]

## Related notes