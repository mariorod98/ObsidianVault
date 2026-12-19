---
created: 2026-12-06
last updated: 2026-12-19
tags:
- state/seedling
- on/machine_learning
up: 
---

# Random Forest

Random Forest is a bagging algorithm that uses independent [[Decision Tree]] with sampling of both data points and features.

For the sampling of data points [[Bootstrap sampling]] is used to fit every Decision Tree. This way, each tree will train on a dataset of the same size as the original, missing some points and having others multiple times.

For the sampling of features, this is done at each node split in each tree of the forest. For each node, the splitter draws a random subset of features without replacement and finds the best among those to perform the split.

TODO WRITE ABOUT ERROR COMPUTATION AND HOW IT CAN BE USED TO DETERMINE RELEVANT VARIABLES

To make a prediction, the random forests first makes a prediction for every tree. For regression, it averages the results of the final prediction. For classification, a soft voting strategy is used: all trees give a probability for each label, then these probabilities are averaged and the class with the highest average is selected.

Random Forest provides a feature importance, which is computed by aggregating the feature importance over the trees in the forest. It is generally more reliable than the one provided by a single tree.

The main benefits of using Random Forest is that:
- Using several models trained on different data points and features increases accuracy and reduces [[Overfitting]] (a common problem with [[Decision Tree]]).
- It can measure the importance of each feature, which can be used to select the most relevant features for a task.
- Trees can be built in parallel, speeding up the training process.
- As it uses behaviour trees, it is robust against [[outliers]] and [[noise]]. It also works with numerical variables unscaled and categorical variables unprocessed.

The main drawbacks are:
- It consumes much more memory and time than simpler models. The prediction time is higher because of this. If time and memory are important in an application, it might make sense to use a linear model instead.
- Interpreting the decisions of a Random Forest is much more difficult than interpreting the decisions of a Decision Tree.
- It doesn't tend to perform well on very high dimensional, sparse data, such as text data. For this kind of data, linear models might be more appropriate.

## When to use it?
TODO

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

## Hyperparameters

- `max_features` defines the number of features each [[Decision Tree]] is trained on. A high value makes trees more similar to each other but they are able to fit the data easily, using the most distinctive features. A low value means the trees will be quite different, but each tree will need to be very deep to be able to fit the data well. 
- `n_estimators` defines the number of trees to train.

## Examples

Training a Random Forest over the Breast Cancer dataset:
```python
X_train, X_test, y_train, y_test = train_test_split(
    cancer.data, cancer.target, random_state=0)
forest = RandomForestClassifier(n_estimators=100, random_state=0)
forest.fit(X_train, y_train)

print("Accuracy on training set: {:.3f}".format(forest.score(X_train, y_train)))
print("Accuracy on test set: {:.3f}".format(forest.score(X_test, y_test)))
```

Displaying the frontiers of each Decision Tree:
```python
fig, axes = plt.subplots(2, 3, figsize=(20, 10))
for i, (ax, tree) in enumerate(zip(axes.ravel(), forest.estimators_)):
    ax.set_title("Tree {}".format(i))
    mglearn.plots.plot_tree_partition(X_train, y_train, tree, ax=ax)

mglearn.plots.plot_2d_separator(forest, X_train, fill=True, ax=axes[-1, -1],
                                alpha=.4)
axes[-1, -1].set_title("Random Forest")
mglearn.discrete_scatter(X_train[:, 0], X_train[:, 1], y_train)
```

## References

[[Introduction to Machine Learning with Python - A Guide for Data Scientists]]

## Related notes

[[Ensemble]]