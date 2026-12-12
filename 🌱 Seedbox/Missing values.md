---
created: 2026-12-07
last updated: 2026-12-07
tags:
  - state/seedling
  - on/machine_learning/preprocessing
up: "[[Preprocessing]]"
---

# Missing values

The datasets we want to train our models on might have values missing from them. Generally, models do not handle well data that is missing, so we have to treat it before training the models.

There are several ways to treat missing values and none is better than the others. Each one has its use case.

## Eliminating missing values
The simplest and most straight-forward is to eliminate the data that is missing. Usually, this is done by removing the samples that contain the missing value. However, it can be interesting to remove a feature if most of its values are missing.

**When to use it?**

## Imputing missing values
This technique consists of interpolating the missing values with the other samples that do contain the value. 

The imputation is *univariate* if it is computed using only non/missing values of the same feature. The imputation is *multivariate* if it uses the entire set of available features.

For univariate imputation, the most common interpolations are:
- Use the **mean** of the value.
- Use the **median** of the value.
- Use the **mode** of the value.

For multivariate imputation, they are: 
- TODO

## Examples

### Python
Counting NAs with pandas
```python
# returns, for each feature, the amount of NAs
df.isnull().sum()
```

Removing missing values
```python
# removes samples that contain a missing value
df.dropna()

# removes columns that contain a missing value
df.dropna(axis=1)

# only drop rows where all columns are NaN
df.dropna(how='all')  

# drop rows that have not at least 4 non-NaN values
df.dropna(thresh=4)  

# only drop rows where NaN appear in specific columns (here: 'C')
df.dropna(subset=['C'])
```

Imputting missing values with univariance methods
```python
from sklearn.preprocessing import Imputer

# if the axis is set to 1, the mean of the rows is computed
# other strategies are 'median' and 'most_frequent'
imr = Imputer(missing_values='NaN', strategy='mean', axis=0)
imr = imr.fit(df)
imputed_data = imr.transform(df.values)
```

## References
[8.4. Imputation of missing values — scikit-learn 1.9.1 documentation](https://scikit-learn.org/stable/modules/impute.html)

[[Python Machine Learning]]
## Related notes

