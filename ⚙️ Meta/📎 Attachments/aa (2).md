que es el recall score? otras medidas de veradero/falso positivo/negativo.


## Da la varianza de `x1`, `x2` y `x3` y el cociente de la de `x3` respecto a la media de las de `x1` y `x2`. ¿Qué forma tiene el histograma de `x3`? Apóyate en la mediana de `\|x3\|`, en su percentil 95 y en su máximo.

1Las varianzas son x1= 27.38, x2= 11.73 y x3= 1955.51. El cociente de x3 respecto a la media es... TODO. Respecto al histograma de x3, se trata de una distribución en campana extremadamente apuntada. Podemos ver la casi totalidad de sus valores se encuentran concentrados en valores cercanos al 0, pero que presenta outliers muy alejados. Por ejemplo, su máximo es de 458.31. TODO HACER HISTOGRAMA MAS SEGMENTADO.

## Interpreta la tabla: ¿qué modelos cambian su accuracy de forma apreciable al añadir `x3` sin escalar (b), y cuánto? ¿Qué parte de ese cambio recupera cada uno al escalar (c)?

El modelo que experimenta un mayor cambio (a peor) es el SVM polinomial (-0.2043) seguido del k-NN (-0.1220) y el SVM radial (-0.1093). El resto de modelos tienen mucha menos variación. De entre estos tres modelos, el SVM polinomial es el que más puntuación recupera al escalar los datos (-0.0247) seguido del k-NN (-0.0307) y el SVM radial (-0.0240). Cabe destacar también que el SVM sigmoide es el único modelo que gana precisión con x3 sin estandarizar (+0.0113) y la pierde al estandarizar (-0.447), aunque los valores no son muy significativos.

## Clasifica los diez modelos en sensibles e insensibles al escalado y justifica cada caso por cómo usa el modelo las variables (distancias, productos escalares, umbrales sobre cada variable, estimaciones por variable y clase, invariancia ante transformaciones lineales). Distingue el efecto de añadir `x3` del efecto de escalarla. ¿Algún modelo no se comporta como esperabas? Explícalo con tus cifras.

- k-NN es sensible al escalado. k-NN utiliza la distancia entre puntos para determinar los vecinos más cercanos. Este mecanismo no funciona correctamente si las escalas de los atributos de la variable son muy distintas. Una variable cuyo rango sea mucho mayor que el resto, como es en nuestro caso, tendrá un peso mucho mayor en el algoritmo.
- SVM es sensible al escalado. Al igual que el k-NN, se trata de medir distancias, en este caso de los puntos al hiperplano que divide a los puntos en clase. Por lo tanto, las variables con un rango mayor tendrán más influencia. Respecto a los kernels, el kernel polinomial añade nuevas dimensiones mediante el producto escalar de las variables. Esto hará que esa diferencia entre rangos sea aún mayor con cada nueva dimensión. El kernel radial utiliza la distancia al cuadrado entre los puntos, si esta distancia es muy alta, el resultado del kernel va a ser extremadamente cercano a 0 y el algoritmo TODO ???
- SVM es sensible al escalado. En general, el SVM es sensible al escalado ya que su objetivo es dividir el conjunto de datos mediante hiperplanos, utilizando para ello la distancia de los puntos al hiperplano. Dependiendo del kernel que se utilice, esta sensibilidad puede ser mucho mayor y llegar a ser catastrófica.
	- Kernel lineal. Este kernel utiliza el producto escalar entre los puntos. La variable x3 dominará este kernel porque en la mayoría de casos la distancia será muy pequeña y luego tendrá distancias de +400 puntos con los outliers.
	- Kernel polinómico. Igual que con el lineal, realiza el producto escalar entre los puntos. sin embargo, el resultado es mucho más catastrófico en este kernel puesto que este resultado se eleva al grado indicado (3 en nuestro caso). La predominancia de x3 será muchísimo más significativa.
	- Kernel radial. Al calcular el kernel se calcula la distancia al cuadrado entre dos puntos, x3 tendrá mucha más influencia en este valor que x1 y x2. Además, cualquier diferencia moderada de x3 va a ser tan grande que el kernel tendrá un valor extremadamente cercano al 0 (o 0 directamente).
- El árbol de decisiones no es sensible al escalado. El criterio de partición utiliza el valor de los datos para particionar un nodo hoja. Este criterio de partición construye un hiperplano de partición observando cada variable de forma independiente, para así obtener un hiperplano ortogonal a cada eje. De esta forma, la diferencia de rangos entre las variables no tiene ningún efecto en la partición de los datos.
- El Naive Bayes Gaussiano no es sensible al escalado. Este algoritmo asume (por eso naive) que cada variable es independiente y, por ende, las analiza de forma independiente. Para cada variable, el algoritmo utiliza la media y la desviación estándar de la variable para estimar la probabilidad de cada variable de forma independiente.
- LDA no es sensible al escalado. LDA busca maximizar la dispersion entre clases y minimizar la dispersión dentro de una misma clase. Para ello, proyecta los datos maximizando la separación entre las medias de las clases dividida por la varianza dentro de cada clase. En esta ecuación, la escala afecta tanto al numerador (la distancia entre medias de las clases) como al numerador (la suma de las varianzas intraclase). TODO TERMINAR
- QDA no es sensible al escalado.
- La regresión logística es sensible al escalado.
- En la teoría, tanto el el SVM lineal como la regresión logística son sensibles al escalado, pero nuestros resultados arrojan que no hay diferencia significativa entre los resultados de a, b y c. Sus resultados son bastante malos (precisión de 0.5 y 0.52, respectivamente) por lo que ha habido un underfitting importante. Esto parece indicar que los datos no son linealmente separables) LDA también es lineal y también ha obtenido una precisión cercana al 0.5), por lo que los algoritmos son incapaces de dividir las clases correctamente. Por lo tanto, estandarizar los datos no tiene un efecto significativo ya que son incapaces de clasificar los datos con y sin estandarización. TODO AÑADIR CIFRAS PROPIAS

## Tras escalar sigue habiendo una pérdida residual respecto a (a) en k-NN, SVM radial y SVM polinomial. ¿Por qué `x3` sigue estorbando aunque ya no domine las distancias? Apóyate en alguna cifra propia (por ejemplo, la distancia típica entre vecinos con y sin `x3`).

TODO


## Compara los tres valores de `gamma='scale'` que has calculado y explica, en términos del ancho del kernel, qué implican para la SVM radial.

El algoritmo de scikit-learn calcula gamma como 1 / (n_features * X.var(). Existe una relación inversamente proporcional entre gamma y el ancho del kernel ($$\gamma = \frac{1}{2\sigma^2} \quad \Longleftrightarrow \quad \sigma = \frac{1}{\sqrt{2\gamma}}$$). Esto quiere decir que cuando gamma es más pequeño, el ancho del kernel es mayor. Como gamma depende de la varianza global, al añadir x3 sin escalar esta explota y hace que gamma sea muchísimo más pequeño (de 0.025 a 0.0005). Un gamma más pequeño resulta en un ancho de kernel más amplio, por lo que se tiene en cuenta vecinos mas lejanos al clasificar los datos. Al estandarizar el conjunto, pasa lo contrario, la varianza global es más baja (1, para ser exactos) y se obtiene un ancho de kernel más estrecho.

## Explica cómo funciona tu `evaluate_cv`: con qué datos se ajusta cada paso (escalado, modelo, elección de hiperparámetros) y con qué datos se calcula la accuracy que devuelve.


##  ¿Qué dos familias obtienen mejor accuracy CV? Da sus cifras y la de la tercera, y compara la diferencia entre las dos primeras con su desviación entre pliegues.
SVM radial y k-NN y el árbol de decisiones son las tres familias que mejor accuracy obtienen en CV (0.836, 0.827 y 0.739, respectivamente). Entre las dos primeras familias, tienen una desviación típica entre plieges de 0.019 (SVM radial) y 0.015 (k-NN).


## Con la accuracy por región y el _recall_ por clase, describe en qué regiones y en qué clases acierta y falla cada uno de los tres modelos de frontera lineal (SVM lineal, LDA y regresión logística), y relaciona lo que ves con la forma de sus fronteras en la cuadrícula de 2x5.
SVM lineal solo es capaz de dividir el 


##  En la región `RIGHT`, compara la accuracy de SVM lineal, SVM polinomial, SVM radial y árbol. Describe la disposición de las clases en esa región a partir de las figuras y relaciónala con el número de hojas del árbol elegido.

## Compara LDA y QDA en conjunto y dentro de `LEFT` (punto 5 de la Implementación), y compáralos dentro de `LEFT` con naive Bayes y la regresión logística. Relaciona las diferencias con las matrices de covarianzas y los determinantes de las clases 0 y 1 en `LEFT`.

## En `BAND`, compara la accuracy CV de k-NN con `k=1`, `k=15`, `k=51` y el `k` elegido por la búsqueda. ¿Cómo cambia la forma de la frontera en esa región al variar `k`?

## Con los seis modelos del punto 4 de la Implementación: compara el _recall_ de la clase 2 para `k` = 1, 15 y 51; compara la accuracy de entrenamiento y la CV de la SVM radial para cada `gamma`; y describe la frontera en `BAND` con `gamma=0.03` y con `gamma=10`. Relaciona lo que ves con el ancho del kernel.

## Agrupa las seis imágenes según el tipo de frontera (rectas, segmentos paralelos a los ejes, curvas suaves, fronteras irregulares con regiones aisladas) y di qué familias son compatibles con cada grupo.

- Rectas: ninguna de las familias de las imágenes concuerdan con esta categoría. Aquí entrarían clasificadores lineales como SVM lineal, regresión logística o LDA.
- Segmentos paralelos a los eje: los árboles de decisión es la familia que suele producir este tipo de fronteras ya que segmentan los datos con líneas ortogonales a cada eje.
- Curvas suaves. el SVM polinomial y el QDA producen este tipo de fronteras al dividir el espacio con funciones de mayor grado que una recta.
- Fronteras irregulares con regiones aisladas. el k-nn y el SVM radial generan estas fronteras al basarse en la vecindad local para generar los grupos. 


## Elige las dos imágenes que más te ha costado distinguir. ¿Qué rasgo de la frontera las separa y en qué zona del plano se ve? ¿Qué experimento numérico (con una cifra, por ejemplo de accuracy) apoya tu decisión?

Las dos imágenes que más me han costado distinguir son la cuarta (k-NN con n=1) y la sexta (SVM radial con gamma=5). En las dos imágenes los datos se agrupan de forma muy similar, con un claro overfitting. La diferencia principal está en como crean sus fronteras. Con el k-NN, las fronteras estan compuestas por líneas rectas que buscan la distancia media entre los puntos. Se puede ver claramente en la región de la banda derecha, donde los puntos azules generan su área cortando por la mitad el espacio con los puntos naranjas más cercanos. Por el otro lado, el SVM radial genera area circulares que engloban al punto, con unas fronteras mucho más curvas y naturales. TODO CIFRAS



## Para una imagen en la que el hiperparámetro sea difícil de precisar, reproduce la frontera con dos valores distintos y explica por qué es difícil fijarlo con exactitud a partir de la imagen.

La imagen que más me ha costado obtener es la del árbol de decisiones porque es más complicado ver el efecto que tendrá el valor de los parámetros en su resultado. Al principio estuve probando varios valores del ccp_alpha ya que este define cuantos cortes se realizan. Pero aunque conseguía aumentar y reducir el número de cortes, no conseguía la forma exacta.
Entonces decidí utilizar el hiperparámetro de max_depth ya que este también reduce el número de cortes que el algoritmo puede generar para una región.

TODO REPRODUCIR