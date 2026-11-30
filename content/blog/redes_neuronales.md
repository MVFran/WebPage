---
title: Redes Neuronales
description: Introducción a las redes neuronales
date: 2026-07-29
tags: [Deep Learning]
---

# Deep Learning

## El perceptrón y el perceptrón multicapa

En los modelos de Deep Learning, se cuenta con unidades básicas las cuales podemos considerar una única neurona, estos modelos, que tienen por nombre \textit{Perceptrones}, tienen un funcionamiento bastante sencillo en el cual se considera un vector de entrada $\vec{x} = (x_1, x_2, \cdots, x_n)$, asociado a este vector tenemos un vector de pesos $\vec{w} = (w_1, w_2, \cdots , w_n)$, además de un término adicional conocido como sesgo (o bias). El vector de pesos y el sesgo, en un inicio tienen valores aleatorios, los cuales van a refinarse durante el proceso de entrenamiento para acercarse lo más posible a la predicción deseada, para procesar ambos vectores a través del modelo es necesario hacer la suma del producto entrada a entrada de los vectores (producto punto entre $\vec{x}$ y $\vec{w}$) más el sesgo:
$$
\zeta = \sum_{i = 1}^n \vec{x}_i \cdot \vec{w}_i + \vec{b}
$$
El sesgo $\vec{b}$ es importante, pues nos va a ayudar a desplazar la función de activación, lo que le brinda una mayor flexibilidad al modelo para poder ajustarse a los datos sin importar si las entradas son nulas. Posteriormente se aplica una función no lineal (conocida como función de activación) $\sigma$ sobre $\zeta$, dicha función tiene como objetivo capturar las relaciones no lineales en los datos para mejorar las predicciones $\vec{Y}$. 
$$
\vec{Y} = \sigma(\zeta) = \sigma \left( \sum_{i=1}^n \vec{x}_i \cdot \vec{w}_i + \vec{b} \right)
$$
Existen muchas funciones de activación que pueden usarse, entre las más comunes tenemos ReLU (Rectified Linear Unit), la tangente hiperbólica (tanh) o la función sigmoide, las cuales se muestran a continuación:
![funciones_activacion](/assets/img/funciones_activacion.png)
*Funciones de activación más comunes: ReLU, tangente hiperbólica y sigmoide.*

