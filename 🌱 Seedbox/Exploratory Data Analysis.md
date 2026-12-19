---
created: 2026-12-12
last updated: 2026-12-19
tags: 
- state/seedling
up: 
---

# Exploratory Data Analysis

Exploratory Data Analysis (EDA) is the first step prior to training a machine learning model. Its objective is to understand the datasets we are working with: understand the structure, detect patterns, identify anomalies, check relationships between variables, etc.

## Descriptive statistical analysis
In this step, we compute some base statistics to get a first glance at the data.  It can be performed before the data cleaning, to aid us during that process; or after the cleaning, to get information from the actual data we are going to use.

There are two componentes to compute:
1. **Measures of central tendency**. We compute measures that represent the center of the variable distribution: mean, median, mode.
2. **Measures of dispersion**. Range, quartiles, variance, standard deviation.

### Examples
In python, we use the `DataFrame` methods to get this information.
```python
# shows several of the statistics mentioned before for every numerical variable in the data frame
df.describe()

# there are also several methods to get the specific statistic measure
df.mode()
df.median()
df.var()
```

In R, we can use the method `summary` to get a list of these measures:
```R
summary(data)
```

## Categorical variables

For categorical variable, we check what are the categories of the variable and how many observations represent them.

If there are a lot of categories (for example > 10) where the data is not homogeneously distributed, it might be interesting to remove all categories lower than a threshold number of samples and create a category 'Other'.

Categorical variables may contain categories for missing values or not specified values.

### Examples
```python
# display all the categories of the variable
accidents['local_authority_ons_district'].unique(9)

# display the number of observations that belong to each category
accidents['local_authority_ons_district'].value_counts().to_frame()
```

## Inferential statistical analysis
TODO APUNTES TIPOLOGIA DE DATOS

## Check correlation between variables
```python
# create dataframe from data in X_train
# label the columns using the strings in iris_dataset.feature_names
iris_dataframe = pd.DataFrame(X_train, columns=iris_dataset.feature_names)
# create a scatter matrix from the dataframe, color by y_train
pd.plotting.scatter_matrix(iris_dataframe, c=y_train, figsize=(15, 15),
                           marker='o', hist_kwds={'bins': 20}, s=60,
                           alpha=.8, cmap=mglearn.cm3)
```

## References

## Related notes