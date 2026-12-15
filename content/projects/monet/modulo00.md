---
title: Morfometría Geométrica
date: 2026-10-27
order: 1
---

# ¿Qué es la morfometría geométrica?

La morfometría geométrica es la rama de la biología que estudia de forma cuantitativa la **forma** de las estructuras biológicas y la manera en que varía entre organismos. A diferencia de la morfometría tradicional, que trabaja principalmente con distancias y ángulos, conserva la geometría de la estructura mediante las coordenadas de sus **landmarks**.

Los landmarks son marcas anatómicas homólogas, identificables y repetibles entre especímenes, como la intersección de dos suturas, el extremo de una estructura o un punto de máxima curvatura. El conjunto de $K$ landmarks de un mismo espécimen forma una **configuración**, es decir, la representación geométrica de su forma.

En morfometría geométrica, la forma es la información que permanece después de separar tres propiedades que no la definen: la **posición** en la imagen, la **escala** o tamaño y la **rotación**. Dos configuraciones tienen la misma forma si una puede superponerse sobre la otra mediante una traslación, un escalamiento y una rotación. Para poder compararlas es necesario medir el tamaño, eliminar esas diferencias y alinear los landmarks.

## Tamaño del centroide

El **tamaño del centroide** es una medida del tamaño de la configuración que se usa como referencia para eliminar la escala. Sea una configuración $X$ de $K$ landmarks, con coordenadas $\mathbf{x}_i=(x_i,y_i)$ para $i=1,\ldots,K$. Su centro es el promedio de las coordenadas:

$$
\bar{\mathbf{x}}=\frac{1}{K}\sum_{i=1}^{K}\mathbf{x}_i.
$$

El tamaño del centroide se define como la raíz de la suma de las distancias al cuadrado de cada landmark respecto a ese centro:

$$
\operatorname{CS}(X)=\sqrt{\sum_{i=1}^{K}\left\lVert \mathbf{x}_i-\bar{\mathbf{x}}\right\rVert^2}.
$$

Esta cantidad describe qué tan dispersos están los landmarks alrededor de su centro. Si una configuración se escala por un factor $\alpha>0$, su tamaño del centroide también se multiplica por $\alpha$; por eso mide **tamaño** y no forma. Al dividir las coordenadas entre $\operatorname{CS}(X)$ se obtiene la configuración normalizada:

$$
\tilde{\mathbf{x}}_i=\frac{\mathbf{x}_i-\bar{\mathbf{x}}}{\operatorname{CS}(X)}.
$$

La configuración $\tilde{X}$ queda centrada en el origen y con tamaño del centroide igual a 1, de modo que las comparaciones posteriores ya no dependen del tamaño del espécimen ni de las unidades de la fotografía.

## Superposición de Procrustes

Para comparar dos configuraciones $X$ y $Y$ con el mismo número de landmarks correspondientes, la superposición de Procrustes busca la escala, la rotación y la traslación que hacen que los landmarks de ambas queden lo más cerca posible. El objetivo es minimizar la suma de las distancias al cuadrado entre cada landmark de $X$ y su correspondiente en $Y$:

$$
\min_{s>0,\;\theta\in[0,2\pi),\;\mathbf{t}\in\mathbb{R}^2}
\sum_{i=1}^{K}
\left\lVert
\mathbf{x}_i-\left(s\,R(\theta)\,\mathbf{y}_i+\mathbf{t}\right)
\right\rVert^2,
$$

donde $s$ es el factor de escala, $\mathbf{t}$ es la traslación y $R(\theta)$ es la matriz de rotación de ángulo $\theta$:

$$
R(\theta)=
\begin{pmatrix}
\cos\theta & -\sin\theta\\
\sin\theta & \cos\theta
\end{pmatrix}.
$$

El centrado elimina la traslación y la normalización por el tamaño del centroide elimina la escala. Una vez hecho esto, solo queda encontrar la rotación óptima que mejor alinea ambas configuraciones. La diferencia residual es la **distancia de Procrustes**:

$$
d_P(X,Y)=
\min_{\theta\in[0,2\pi)}
\sqrt{
\sum_{i=1}^{K}
\left\lVert
\tilde{\mathbf{x}}_i-R(\theta)\,\tilde{\mathbf{y}}_i
\right\rVert^2
}.
$$

La distancia de Procrustes vale 0 cuando ambas configuraciones tienen la misma forma —aunque difieran en posición, tamaño o rotación— y aumenta cuanto mayor es la diferencia geométrica entre ellas. Cuando se comparan muchos especímenes, la **superposición generalizada de Procrustes** alinea progresivamente todas las configuraciones respecto a una forma media o consenso, y las coordenadas resultantes se utilizan para analizar la variación de forma.

En paleontología, estas herramientas permiten comparar especies, estudiar cambios evolutivos, analizar la variación durante el desarrollo, detectar asimetrías o evaluar diferencias funcionales entre estructuras. El punto de partida siempre es el mismo: obtener las coordenadas de los landmarks de cada espécimen. Ese es también el paso donde aparece el principal cuello de botella.

# El cuello de botella: el tiempo de digitalización

Antes de aplicar cualquier análisis morfométrico hay que construir el conjunto de datos. Esto implica preparar los especímenes, fotografíarlos en condiciones comparables y colocar cada landmark sobre cada imagen utilizando herramientas de digitalización como tpsDig. Solo después se superponen las configuraciones y se estudia la variación de forma.

Aunque marcar un landmark puede parecer una tarea rápida, el tiempo se acumula a medida que crece el número de especímenes y de landmarks por espécimen. La duración depende de la cantidad de ejemplares, la calidad y orientación de las fotografías, la complejidad de la estructura, la experiencia del especialista y el tiempo dedicado a verificar la repetibilidad. En un estudio pequeño, la digitalización puede llevar días o semanas; en proyectos con cientos o miles de especímenes, o cuando intervienen varios observadores, puede extenderse durante meses.

Este cuello de botella tiene varias consecuencias:

- **Limita el tamaño de muestra:** digitalizar más especímenes implica invertir más tiempo, lo que restringe la potencia de los análisis estadísticos y la variedad de especies o poblaciones que se pueden incluir.
- **Retrasa los proyectos:** una parte importante del tiempo disponible se consume en generar los datos antes de poder analizarlos e interpretarlos.
- **Concentra el esfuerzo en trabajo repetitivo:** el tiempo del especialista se dedica a colocar landmarks que en muchos casos siguen patrones anatómicos similares.
- **Introduce error de medición:** la colocación manual no es perfecta; la precisión y la repetibilidad deben comprobarse, y una parte de los landmarks puede requerir revisión o volver a digitalizarse.

La digitalización manual es, por tanto, uno de los principales factores que limitan la escala y la velocidad de los estudios morfométricos.

# Nuestra propuesta

**MorphoNet** es un modelo de aprendizaje profundo diseñado para automatizar la colocación de landmarks en imágenes de especímenes biológicos. Recibe una fotografía, propone las coordenadas de cada landmark y estima la incertidumbre de cada predicción. El objetivo es reducir el tiempo de digitalización sin renunciar al control del especialista.

El flujo está pensado para trabajar con pocos especímenes y devuelve los resultados en formatos compatibles con las herramientas habituales de digitalización, como archivos `.tps` que pueden abrirse y corregirse en tpsDig. El especialista no necesita marcar todos los landmarks desde cero: revisa la propuesta del modelo, corrige primero los landmarks con mayor incertidumbre y puede reincorporar los datos corregidos para mejorar el modelo.

La propuesta no busca sustituir el criterio del especialista, sino automatizar la primera colocación de landmarks y concentrar la revisión humana en los casos que realmente la necesitan. En las siguientes secciones se explica cómo funciona el flujo completo del modelo, desde la preparación de los datos hasta la predicción en imágenes nuevas.
