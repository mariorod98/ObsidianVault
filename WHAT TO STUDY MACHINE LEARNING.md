# TODO UNSUPERVISED LEARNING
- What is ARI score?
- What is silhouette score?
- What is the inertia score?
- What is KMeans, what parameter it has, what pitfalls it has.
- What is DBSCAN, how does the eps affect the results, how does it handle noise and low density? how does it discard values as noise?
- What is agglomerative clustering? how does linkage affect the result?
- what are the key differences between kmeans, dbscan and agglomerative clustering? what is each strong and weak to? for each case, what datasets are pitfalls?
- what is the normalized mutual info score?


- related to pandas, how to display a histogram of values
- related to pandas, how to clean nulls
- related to pandas, how to clean duplicates
- How to plot the contents of a dataframe (`df.plot(kind='bar')`)
- what are the different types of normalization? L1, L2 and Linf?
- how to create a dataframe from a list or np.array?
- how to load a dataframe from a file

- 2.2. Generalization, Overfitting, and Underfitting from Introduction to Machine Learning with Python



# TODO SUPERVISED LEARNING

# TODO GENERAL
[1.11. Ensembles: Gradient boosting, random forests, bagging, voting, stacking — scikit-learn 1.9.1 documentation](https://scikit-learn.org/stable/modules/ensemble.html)

Leer libro [Introduction to Machine Learning](https://learning.oreilly.com/library/view/introduction-to-machine/9781449369880/) y crear páginas acorde a los siguientes temas:
- Cross validation (Capitulo 5)
- Grid Search
- Use figure 5-7 of the book
- Pipeline (Capitulo 6)


TODO QUE ES EL COEFICIENTE DE VARIACION (O COCIENTE RESPECTO A LA MEDIA) https://es.wikipedia.org/wiki/Coeficiente_de_variaci%C3%B3n

  Curvas ROC y AUC [Clasificación: ROC y AUC  \|  Machine Learning  \|  Google for Developers](https://developers.google.com/machine-learning/crash-course/classification/roc-and-auc?hl=es-419)

https://www.youtube.com/watch?v=efR1C6CvhmE

  

tipos de curva: simetrica, asimetrica derecha, asimetric aizquierda y curtosis leptocurtica mesocurtica y platicurtica

  

for each algorithm

- what problem do they handle well/poorly and why?

- what are the hyperparameters used for?

- what are they sensible to? outliers? scaling? noise?


data leakage (variables agregadas en el dataset de paciente)
Evaluación de disponibilidad en el momento del alta. Todas las variables clínicas, demográficas y administrativas del episodio se conocen al alta.  Sin embargo, los identificadores (patient_id, admission_id) no son variables clínicas y variables agregadas sobre todas las filas de un paciente (ej. total de ingresos en el dataset) filtrarían información futura (data leakage) en train.


[Medium](https://medium.com/@mikedsouza/understanding-covariate-shift-batch-normalization-0b0a4f7ba8d7)



TO READ
[A systematic approach for designing a HBM Pilot Study for Europe](https://doi.org/10.1016/j.ijheh.2013.07.004)
[stat.berkeley.edu/\~breiman/bagging.pdf](https://www.stat.berkeley.edu/~breiman/bagging.pdf)


## OTRAS COSAS
- Curves in general, 
- Bezier curves