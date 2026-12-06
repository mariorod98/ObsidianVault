---
created: 2026-12-06
last updated: 2026-12-06
tags:
- state/seedling
- on/machine_learning
up: "[[🤖 Machine Learning]]"
---

# Ensemble

Ensemble is a technique that combines of different machine learning models to improve the performance and generalisation of a problem. Instead of using a single model for the prediction, an ensemble uses a set of different models to have a more precise and robust global model.

There are two types of ensembles: **parallel** and **sequential**.

## Parallel Ensembles
In this type of ensemble, several (usually different) models are trained in parallel with the dataset. Then their output is combined into a final prediction. For this category, there are two different approaches: bagging and boosting.

### Bagging
Bagging consists on using [[sampling with replacement]] to generate hundreds or thousands of subsets. Then, a model is trained with one of the subsets.

![[Pasted image 20261206180758.png]]

To add more variability, the generated subsets can use a dimensionality $m' \leq m$ so that not all the same variables are available for each model. This can hep reduce the degree of [[colinearity]] between variables.

The typical model used for bagging is [[Decision Tree]] with limited depth. This way, they are fast to execute and the errors of each model, that can appear due to the simplicity, are minimised when computing the decision of the majority.

In bagging, the final decision is taken by [[majority voting]].

### How to combine predictions
In a classification problem, the ensemble has different techniques to chose the resulting class. For example, [[majority voting]], [[weighted voting]] or average .

## References

## Related notes