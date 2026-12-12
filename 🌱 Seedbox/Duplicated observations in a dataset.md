---
created: 2026-12-12
last updated: 2026-12-12
tags: 
- state/seedling
up: 
---

# Duplicated observations in a dataset

Check for duplicated observations in Python. ==Keep in mind that the dataset may have unique IDs were the rest of the columns have identical information==.

```python
# counts the number of duplicates
venues.duplicated().sum()

# checks duplicates based on specific columns (in case that the observations have unique IDs)
venues.duplicated(subset=['name', 'address']).sum()

# inspect duplicates without a specific column
cols_to_check = venues.columns.drop('ID') venues.duplicated(subset=cols_to_check).sum()

# inspect the duplicates
venues[venues.duplicated(keep=False)].sort_values(by=list(venues.columns))

# remove duplicates
venues = venues.drop_duplicates(subset=['name', 'address'], keep='first').copy()

```

## References

## Related notes