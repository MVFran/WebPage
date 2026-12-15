---
title: Flujo del modelo
date: 2026-11-30
order: 2
---

# Flujo general: automatizar la colocación de landmarks

La morfometría geométrica estudia la forma de estructuras biológicas a partir de landmarks: puntos anatómicos homólogos que se marcan sobre una fotografía. Digitalizarlos manualmente es una tarea lenta y especializada, especialmente cuando se trabaja con muchos especímenes o con colecciones paleontológicas.

MorphoNet es un modelo de aprendizaje profundo que **automatiza la colocación de esos landmarks**. Recibe una fotografía del espécimen y devuelve las coordenadas de cada punto, junto con una estimación de cuánta incertidumbre tiene en cada uno. La idea es que el especialista no empiece marcando desde cero, sino revisando y corrigiendo una propuesta inicial, concentrando su atención en los puntos que el modelo señala como dudosos.

El flujo se organiza en tres etapas, implementadas cada una en un notebook de Colab:

1. **Procesamiento:** se leen las imágenes y los landmarks de referencia, se validan, se dividen los especímenes y se genera el conjunto de entrenamiento aumentado.
2. **Entrenamiento:** se entrena el modelo o un ensamble de modelos y se evalúa su precisión con especímenes que nunca vio.
3. **Predicción:** se colocan automáticamente los landmarks en imágenes nuevas y se entregan los resultados junto con avisos para su revisión.

# Escasez de datos de entrenamiento

Los modelos de inteligencia artificial suelen requerir cantidades enormes de datos etiquetados. En paleontología esto no es posible: los especímenes disponibles son pocos y obtener las etiquetas implica que un especialista digitalice manualmente cada landmark. El problema no es solo la escasez, sino también el costo de generar cada ejemplo.

Por eso, uno de los objetivos de MorphoNet es aprender con muy pocos especímenes. El modelo se desarrolló para funcionar con alrededor de **50 especímenes**, cada uno con su fotografía y su archivo de landmarks (`.tps`). Más que acumular imágenes, el reto es aprovechar al máximo cada ejemplar y lograr que el conocimiento aprendido se transfiera a imágenes nuevas.

El objetivo final no es únicamente acertar en las coordenadas, sino conservar la **forma** de los especímenes: que la variación entre los puntos predichos refleje la variación morfológica real y sirva para análisis posteriores.

# Aumento de datos

El aumento de datos es una práctica común para ampliar un conjunto de entrenamiento. En MorphoNet se aplica de forma intensiva y controlada: a partir de cada espécimen de entrenamiento se generan muchas variantes que simulan condiciones reales de digitalización, como cambios de orientación, encuadre, iluminación, color o calidad de la imagen.

En la configuración actual se generan **130 imágenes aumentadas por cada espécimen de entrenamiento**. Con alrededor de 50 especímenes, se pasa de decenas de ejemplares a más de 5,000 imágenes para desarrollar el modelo. Es importante distinguir ambas cifras: las variantes no son especímenes nuevos, sino versiones del mismo ejemplar que ayudan al modelo a aprender qué es invariante a la cámara y qué es propio de la estructura.

Las transformaciones incluyen:

- **Geométricas:** rotaciones, reflejos, recortes, rellenos y cambios de escala o posición. Los landmarks se transforman con la misma operación, de modo que las etiquetas siguen siendo correctas.
- **Fotométricas:** cambios de brillo, contraste, gamma, tonalidad y saturación, además de oclusiones, desenfoque y ruido.
- **Restricciones según la estructura:** no se aplican reflejos cuando una imagen reflejada no representaría un ejemplar válido, y la amplitud de las rotaciones se ajusta a la diversidad de orientaciones presente en los datos reales.

Durante el entrenamiento se añade otra capa de variación en línea: giros exactos de 90°, reflejos permitidos y cambios suaves de brillo y color en cada época. Así, una misma imagen se ve distinta cada vez que el modelo la recorre, sin necesidad de almacenar más archivos.

El aumento se aplica solo a los especímenes de entrenamiento y validación. Los especímenes de prueba se conservan en su versión original, y la partición se hace siempre **por espécimen**, nunca por imagen aumentada. De este modo, ninguna variante de un ejemplar de prueba puede colarse en el entrenamiento.

# Aprendizaje por transferencia y arquitectura del modelo

Aunque el aumento de datos multiplica las imágenes disponibles, siguen siendo pocos ejemplares para entrenar una red neuronal desde cero. Por eso se utiliza **aprendizaje por transferencia**: se parte de [EfficientNetB0](https://arxiv.org/abs/1905.11946), una red preentrenada con la base de datos [ImageNet](https://www.image-net.org/), que ya ha aprendido a reconocer bordes, texturas, curvas y patrones visuales generales. Ese conocimiento se adapta después a la tarea específica de localizar landmarks en especímenes paleontológicos.

La arquitectura completa funciona así:

1. **Entrada:** la imagen se lleva a 256×256 píxeles, conservando su proporción y rellenando con negro si es necesario.
2. **Extracción de características:** EfficientNetB0 resume la imagen en mapas de características de baja resolución (8×8), con información semántica sobre la estructura.
3. **Decodificador:** tres etapas de sobremuestreo suben la resolución hasta 64×64. Las conexiones de salto toman información de capas intermedias de EfficientNetB0 y la combinan con la señal más general, recuperando detalles finos de bordes y contornos.
4. **Mapas de calor:** la última capa produce un mapa de 64×64 por cada landmark. Cada celda representa la probabilidad de que ese punto esté ahí.
5. **DSNT:** la capa [DSNT](https://arxiv.org/abs/1801.07365) convierte cada mapa de calor en coordenadas continuas mediante su centro de masa. Además, calcula la dispersión del mapa, una medida de cuánto duda el modelo sobre ese landmark.

Predecir mediante mapas de calor tiene ventajas frente a estimar las coordenadas directamente. El mapa conserva la noción espacial de dónde puede estar el punto, permite entrenar toda la red de forma diferenciable y ofrece una señal de incertidumbre. Las coordenadas finales se expresan primero en una escala normalizada y después se devuelven a los píxeles de la imagen original.

# Entrenamiento en dos fases

El entrenamiento se organiza en dos fases para aprovechar lo que EfficientNetB0 ya sabe sin destruirlo en las primeras iteraciones:

- **Fase 1 — entrenamiento de la cabeza:** EfficientNetB0 permanece congelada y solo se entrena el decodificador junto con DSNT. La red aprende a producir mapas de calor y coordenadas para la nueva tarea antes de modificar el extractor de características.
- **Fase 2 — ajuste fino progresivo:** se descongelan gradualmente los últimos bloques de EfficientNetB0, con una tasa de aprendizaje menor. Primero se adaptan las capas más cercanas a la salida y después los bloques anteriores, de forma que el conocimiento visual general se especializa sin perderse.

La pérdida combina dos medidas del error en píxeles —una más exigente con los errores grandes y otra que estabiliza el aprendizaje en los errores pequeños— y un término que favorece mapas de calor concentrados. En cada fase se valida con especímenes que el modelo no ve, se detiene el entrenamiento cuando el error de validación deja de mejorar y se conservan los mejores pesos.

Para mejorar la precisión y obtener una señal de confianza se utiliza un **ensamble**. El grupo de desarrollo se divide en cinco partes (folds): cada modelo se entrena con cuatro quintos y valida con el quinto restante, de modo que los cinco modelos ven configuraciones distintas de especímenes. Al predecir, sus resultados se combinan. El flujo también permite entrenar un modelo único cuando se busca una prueba más rápida.

La partición de prueba, aproximadamente el 20% de los especímenes, queda fuera de todo este proceso: ningún modelo la ve durante el entrenamiento ni se usa para decidir cuándo detenerse.

# Evaluación e incertidumbre

Como los landmarks se predicen para análisis morfométricos, no basta con medir cuántos píxeles se desvía un punto. La evaluación incluye varias perspectivas:

- **Error en píxeles de la imagen original:** distancia entre el landmark digitalizado a mano y el predicho.
- **NME (error medio normalizado):** el error dividido entre el tamaño del espécimen, lo que permite comparar imágenes de distintas resoluciones.
- **Distancia de Procrustes:** diferencia de forma entre la configuración manual y la predicha, después de eliminar posición, tamaño y rotación.
- **Coeficiente RV e ICC:** indican si el modelo conserva el patrón de variación de forma entre especímenes y si cada landmark coincide con su referencia manual.

Las métricas se calculan sobre los especímenes de prueba y también fuera de fold: cada espécimen de desarrollo se evalúa con el modelo que no lo vio durante el entrenamiento. Así se obtiene una estimación con más ejemplares y se comparan el modelo individual, el ensamble y las distintas formas de combinar sus predicciones.

La incertidumbre por landmark combina dos fuentes: el desacuerdo entre los modelos y variantes de la imagen, y la dispersión de los mapas de calor de DSNT. Este valor se normaliza por el tamaño del espécimen y se usa para marcar los puntos más dudosos. El umbral se fijó para señalar aproximadamente el 10% de landmarks con mayor incertidumbre, que en la evaluación concentraban los errores más grandes. Es una herramienta para priorizar la revisión, no una garantía de que el resto sea correcto.

# Inferencia en datos nuevos

Cuando llega una imagen nueva, el flujo de predicción realiza estos pasos:

1. **Preprocesamiento:** se lee la imagen, se respeta su orientación real y se reduce conservando la proporción hasta 256×256 con relleno negro, exactamente como en el entrenamiento.
2. **Predicción:** cada modelo del ensamble produce coordenadas y dispersión para todos los landmarks.
3. **TTA (aumento en predicción):** la imagen se predice también con giros de 90° y, si la estructura no es simétrica, con reflejo. Las coordenadas obtenidas se devuelven a la orientación original y se combinan con las de la imagen sin transformar. Solo se usan las variantes que el modelo vio durante su entrenamiento.
4. **Combinación:** las predicciones de los modelos y de las variantes se integran mediante media, mediana o media ponderada por la seguridad de cada modelo. El notebook elige la configuración con mejores resultados de evaluación.
5. **Coordenadas finales:** los puntos se llevan de la escala de 256×256 a los píxeles de la imagen original y se guardan en el formato `.tps`, con el mismo origen abajo a la izquierda que usa tpsDig.

Los resultados incluyen el archivo `.tps` con los landmarks predichos, una tabla con coordenadas, incertidumbre y aviso de revisión por punto, un resumen por imagen ordenado de la más dudosa a la más segura y visualizaciones de cada imagen con los puntos marcados en rojo cuando conviene revisarlos.

La predicción es automática, pero el control de calidad sigue siendo humano. El especialista abre los resultados en tpsDig, corrige primero los landmarks señalados y puede incorporar las imágenes corregidas al conjunto de entrenamiento. Cada nuevo ejemplar bien digitalizado se convierte así en una mejora para las siguientes versiones del modelo.

# Interfaz del modelo

Actualmente la interfaz de MorphoNet son los tres notebooks de Colab, que permiten ejecutar todo el flujo sin interactuar directamente con el código. No se trata de una aplicación independiente, sino de un entorno de trabajo guiado por formularios y celdas:

- **Notebook 1 — Procesamiento:** se configuran las rutas, el tipo de estructura y las opciones de aumento; se validan las imágenes y los landmarks; se detectan orientación y simetría, y se genera el dataset procesado junto con la partición y los archivos de configuración.
- **Notebook 2 — Entrenamiento:** se elige entre modelo único o ensamble, se entrena con la opción de reanudar si Colab se desconecta y se guardan los modelos, las métricas, las gráficas y la configuración necesaria para predecir.
- **Notebook 3 — Predicción:** se cargan los modelos entrenados y una carpeta de imágenes nuevas; se ejecuta la inferencia con el preprocesamiento y la combinación ya definidos, y se generan el `.tps`, las tablas y las visualizaciones para revisión.

En conjunto, MorphoNet propone un flujo de automatización completo para la colocación de landmarks: reduce el trabajo manual a partir de muy pocos especímenes, entrega una propuesta inicial para cada imagen y dirige la revisión especializada hacia los puntos donde el modelo tiene más dudas.
