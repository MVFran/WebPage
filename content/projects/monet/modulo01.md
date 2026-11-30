---
title: Flujo del modelo
date: 2026-11-30
order: 2
---

# Escases de datos de entrenamiento

Los modelos de Inteligencia Artificial requieren de una cantidad enorme de datos para su entrenamiento, en el caso de la paleontología esto no es posible debido a que normalmente se cuenta con muy pocos datos. Además, lo que buscamos es justamente que se tengan más datos sin la necesidad de etiquetarlos manualmente, por lo que, uno de los objetivos es que podamos usar este modelo con muy pocos datos. El modelo que se desarrollo funciona con al rededor de 50 datos.

# Data Augmentation

El aumento de datos es algo común en la preparación de datos, sin embargo, nosotros realizamos un aumento agresivo de los datos, el cual nos permite generar al rededor de 100 imágenes nuevas por cada muestra que se tenga, lo que nos permite pasar de 50 datos a al rededor de 5000.

# Transfer Learning & Fine Tunning

El aumento de datos ya nos brinda una cantidad mucho mayor de muestras para el entrenamiento del modelo, sin embargo aún siguen siendo pocos datos para entrenar desde cero, es por eso que se utiliza un modelo preentrenado ([EfficientNetB0](url)), el cualal haber sido entrenado con la base de datos de [ImageNet](url) ya cuenta con el conocimiento para la detección de texturas, bordes, curvas, etc. Además, se le añade una capa ([DSNT](url)) para la regresión de coordenadas, que es el objetivo que se busca.

# Entrenamiento en dos fases


# Inferencia en datos nuevos

# Interfaz del modelo

