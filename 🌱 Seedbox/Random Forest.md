---
created: 2026-12-06
last updated: 2026-12-06
---

up::
tags:: #state/seedling

# Random Forest

Random Forest is a bagging algorithm that uses independent [[Decision Trees]] with sampling of both data points and features.

TODO WRITE ABOUT ERROR COMPUTATION AND HOW IT CAN BE USED TO DETERMINE RELEVANT VARIABLES

The main benefits of using Random Forest is that:
- Using several models trained on different data points and features increases accuracy and reduces [[overfitting]].
- It can measure the importance of each feature, which can be used to select the most relevant features for a task.
- Trees can be built in parallel, speeding up the training process.
- As it uses behaviour trees, it is robust against [[outliers]] and [[noise]]. It also works with numerical variables unscaled and categorical variables unprocessed.

The main inconvenientes are:
- It consumes much more resources than simpler models. The prediction time is higher because of this.
- Interpreting the decisions of a Random Forest is much more difficult than interpreting the decisions of a Decision Tree.

## Algorithm
```
Require: Training dataset D = {(d1,c1),(d2,c2),...,(dn,cn)} 
Require: Number of trees T, number of features to consider m', number of samples to consider n' 

for t = 1 to T do 
	Randomly select n' samples with replacement to form Dt
	Randomly select m' features from the available m features 
	Build a decision tree using Dt and the selected features 
	Repeat until the tree is fully developed 
end for return 
Set of T trained decision trees
```

## References

## Related notes

[[Ensembler]]