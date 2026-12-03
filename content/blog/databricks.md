---
title: Databricks
description: Qué es Databricks, cómo funciona su arquitectura lakehouse, sus componentes, casos de uso y una comparación honesta con Snowflake, BigQuery y Microsoft Fabric.
date: 2026-10-28
tags: [Data Base, SQL, Databricks, Data]
---

# Databricks: qué es, cómo funciona y cuándo conviene usarlo

Databricks es una plataforma de datos e inteligencia artificial construida sobre la arquitectura **lakehouse**. Nació en 2013 de la mano de los creadores de **Apache Spark**, el motor de procesamiento distribuido que popularizó el análisis de grandes volúmenes de datos. Su propuesta central es unificar en un solo sistema lo que tradicionalmente se resolvía con dos productos separados: un *data lake* para almacenar datos y un *data warehouse* para analizarlos.

Aquí se explica qué problema resuelve, cómo está construido por dentro, qué componentes ofrece y —de forma equilibrada— cuáles son sus ventajas y limitaciones frente a alternativas como Snowflake, BigQuery y Microsoft Fabric.

---

## 1. El problema que resuelve: data lake, data warehouse y lakehouse

Para entender Databricks conviene partir de los dos modelos que intenta reconciliar.

**Data lake.** Almacena datos crudos en su formato original (JSON, CSV, Parquet, imágenes, logs) sobre almacenamiento de objetos barato y casi ilimitado, como Amazon S3, Azure Blob Storage o Google Cloud Storage. Su ventaja es la flexibilidad y el bajo costo de almacenamiento; su desventaja histórica es que, sin una capa de gestión, se convierte en un "pantano de datos": sin esquema, sin transacciones y con calidad difícil de garantizar.

**Data warehouse.** Está optimizado para consultas analíticas sobre datos estructurados. Ofrece esquemas, transacciones y buen rendimiento para *business intelligence*, pero suele ser costoso, rígido y poco adecuado para datos no estructurados o para cargas de *machine learning*.

**Lakehouse.** Es la combinación de ambos: almacenamiento barato y abierto (como un data lake) con las garantías transaccionales y de rendimiento de un data warehouse. La idea es que los mismos datos sirvan para analítica, ingeniería y modelos de IA sin duplicarlos ni moverlos entre sistemas.

Databricks no inventó el término, pero fue uno de los principales impulsores del modelo y construyó su plataforma alrededor de él.

---

## 2. Cómo funciona por dentro

### 2.1 Arquitectura: plano de control y plano de datos

Databricks separa su funcionamiento en dos planos:

- **Plano de control (*control plane*).** Es la parte gestionada por Databricks: la interfaz web, las APIs, el catálogo de metadatos, la orquestación de trabajos y la gestión de clústeres. No almacena los datos del cliente.
- **Plano de datos (*data plane*).** Es la parte que corre en la cuenta de nube del cliente (AWS, Azure o GCP): el cómputo (clústeres) y, sobre todo, el almacenamiento, que permanece en el *bucket* o contenedor del cliente.

Esta separación es importante por dos razones: los datos no salen de la cuenta del cliente, y el cómputo puede crearse y destruirse sin afectar al almacenamiento.

### 2.2 Separación de cómputo y almacenamiento

En un sistema tradicional, cómputo y almacenamiento están acoplados: para consultar más rápido hay que escalar la base de datos completa, y esa capacidad se paga aunque no se use. El lakehouse los desacopla:

- El **almacenamiento** es barato y persistente (almacenamiento de objetos).
- El **cómputo** es efímero y escalable: los clústeres se encienden cuando hay trabajo y se apagan (o escalan a cero) cuando no lo hay.

El resultado práctico es un modelo de pago por uso: si nadie consulta, el costo de cómputo tiende a cero, aunque el almacenamiento siga existiendo.

### 2.3 Delta Lake: la capa que aporta las garantías

El componente que hace posible el lakehouse es **Delta Lake**, una capa de almacenamiento de código abierto que se apoya en archivos Parquet y añade un *transaction log*. Sus características principales son:

- **Transacciones ACID.** Varios procesos pueden leer y escribir de forma concurrente sin corromper los datos.
- **Time travel.** Permite consultar versiones anteriores de una tabla, útil para auditoría y para recuperar estados previos.
- **Schema enforcement.** Por defecto, rechaza escrituras que no respetan el esquema definido.
- **Schema evolution.** De forma explícita y controlada, permite que el esquema cambie (por ejemplo, añadir columnas) sin reescribir toda la tabla.
- **Optimizaciones.** Técnicas como *Z-ordering*, *compaction* o *liquid clustering* mejoran el rendimiento de las consultas.

Al ser un formato abierto, los datos pueden leerse con otras herramientas (Spark, Trino, DuckDB, etc.), lo que reduce la dependencia de un único motor.

### 2.4 Motores de ejecución

Sobre ese almacenamiento, Databricks ejecuta distintos motores según la carga:

- **Apache Spark** para procesamiento distribuido en Python, Scala, SQL o R.
- **Photon**, un motor de ejecución vectorizado escrito en C++ que acelera las consultas SQL y los *pipelines*.
- **SQL warehouses** para consultas analíticas interactivas y *business intelligence*.

### 2.5 Unity Catalog: gobernanza unificada

**Unity Catalog** es la capa de gobernanza de la plataforma. Centraliza el control de acceso, el *lineage* (de dónde vienen y hacia dónde van los datos), la auditoría y la clasificación de datos a nivel de tabla, columna y fila, atravesando todos los *workspaces* y nubes.

---

## 3. Componentes principales

Databricks agrupa su oferta en varios productos. Estos son los más relevantes:

| Componente | Qué hace |
|---|---|
| **Lakeflow** | Ingesta y transformación de datos. Incluye conectores, *pipelines* declarativos (antes Delta Live Tables) y orquestación de trabajos. |
| **Databricks SQL** | Almacén de datos *serverless* para consultas analíticas, *dashboards* y BI. |
| **Lakebase** | PostgreSQL totalmente gestionado y *serverless*, orientado a cargas transaccionales (OLTP) y aplicaciones con agentes de IA. |
| **Mosaic AI / MLflow** | Entrenamiento, seguimiento de experimentos, registro de modelos y despliegue de modelos de *machine learning*. |
| **Delta Sharing** | Protocolo abierto para compartir datos entre plataformas sin replicarlos. |

### 3.1 Lakeflow

Es la familia de herramientas de ingesta y transformación. Sustituye o complementa a los ETL/ELT tradicionales permitiendo traer datos de bases de datos, APIs o almacenamiento y transformarlos dentro del lakehouse, con orquestación y monitoreo integrados.

### 3.2 Databricks SQL

Es el componente analítico. Permite ejecutar consultas SQL complejas sobre grandes volúmenes de datos mediante *warehouses* serverless, sin administrar infraestructura. Se usa para BI, informes, *dashboards* y consultas ad hoc.

### 3.3 Lakebase

Lakebase es la apuesta de Databricks por las cargas **transaccionales**. A diferencia de Databricks SQL, que está pensado para consultas analíticas que escanean muchas filas, Lakebase está diseñado para aplicaciones con muchas operaciones concurrentes de lectura y escritura (OLTP).

Técnicamente es un PostgreSQL gestionado cuya arquitectura separa el cómputo del almacenamiento, lo que le permite escalar a cero, crear ramas (*branches*) de la base de datos y ofrecerse como servicio *serverless*. Su integración con el lakehouse busca evitar el clásico movimiento de datos entre la base operacional y el sistema analítico.

### 3.4 Mosaic AI y MLflow

MLflow es la herramienta de código abierto (creada por el propio Databricks) para rastrear experimentos, registrar modelos y gestionarlos. Mosaic AI añade capacidades de despliegue, *vector search* y construcción de agentes sobre la plataforma.

### 3.5 Delta Sharing

Es un protocolo abierto para compartir datos en vivo entre organizaciones y plataformas sin necesidad de copiarlos. A diferencia de soluciones cerradas, el receptor no tiene que estar en Databricks.

---

## 4. Casos de uso típicos

- **Ingeniería de datos y ETL/ELT.** Construcción de *pipelines* batch y de streaming, con transformaciones declarativas.
- **Business intelligence y analítica.** Consultas SQL, informes y *dashboards* sobre el mismo almacenamiento que usan los ingenieros.
- **Machine learning e IA.** Preparación de datos, entrenamiento, seguimiento de experimentos y despliegue de modelos.
- **Streaming en tiempo real.** Procesamiento de flujos con Spark Structured Streaming.
- **Aplicaciones y agentes de IA.** Con Lakebase como base operacional de baja latencia.

---

## 5. Cómo se usa en la práctica

El flujo habitual de trabajo en Databricks es:

1. **Workspace.** Un entorno web donde conviven notebooks, SQL, jobs y dashboards.
2. **Cómputo.** Se crean clústeres (o *warehouses* serverless) para ejecutar el trabajo; se apagan cuando no se usan.
3. **Desarrollo.** Se escribe código en notebooks (Python, SQL, Scala o R) o se conecta un IDE externo.
4. **Orquestación.** Los *jobs* programan y ejecutan *pipelines* de forma recurrente.
5. **Código como infraestructura.** Con *Repos* y *Asset Bundles* se versiona y despliega todo (jobs, pipelines, permisos) como código.
6. **Branching.** En componentes como Lakebase se pueden crear ramas de la base de datos para probar cambios de forma aislada antes de llevarlos a producción.

---

## 6. Comparación con alternativas

Databricks no es la única opción, y la elección depende del perfil del equipo y del tipo de carga. Esta es una comparación de alto nivel:

| Dimensión | **Databricks** | **Snowflake** | **BigQuery** | **Microsoft Fabric** |
|---|---|---|---|---|
| **Origen** | Apache Spark + Delta Lake | Data warehouse nativo en la nube | Motor analítico de Google (Dremel) | Plataforma unificada sobre OneLake |
| **Formato de datos** | Abierto (Delta/Parquet, compatible con Iceberg) | Propietario (micro-particiones), con soporte creciente de Iceberg | Propietario + BigLake/Iceberg | Abierto (Delta/Parquet en OneLake) |
| **Modelo de cómputo** | Clústeres y *warehouses* serverless | *Virtual warehouses* | *Serverless* por *slots* o por consulta | Capacidades (F-SKU) |
| **Precio** | DBUs + costo de nube (o serverless todo incluido) | Créditos por hora de *warehouse* + almacenamiento | Por bytes consultados o *slots* reservados | Capacidad mensual (F-SKU) |
| **Fortaleza principal** | Ingeniería de datos, ML e IA en un solo lugar | SQL analítico, concurrencia y *data sharing* | Simplicidad *serverless* y ecosistema Google | Integración con Power BI y ecosistema Microsoft |
| **Punto débil típico** | Costo y complejidad de configuración | Formato cerrado y menor profundidad en ML | Menor ecosistema de ML y control fino | Atado al ecosistema Microsoft |

**Snowflake** es el competidor más directo en analítica. Destaca por su simplicidad para equipos SQL, su concurrencia y su mercado de datos compartidos. Databricks, en cambio, suele tener ventaja cuando el trabajo incluye *machine learning*, streaming o procesamiento a gran escala con Spark. En los últimos años ambos han convergido: Snowflake añadió capacidades de Python y datos no estructurados, y Databricks mejoró su rendimiento SQL.

**BigQuery** es muy atractivo si la organización ya vive en Google Cloud: es *serverless*, fácil de operar y escala sin gestión de infraestructura. A cambio, su ecosistema de ML es menos profundo que el de Databricks y el control sobre la ejecución es más limitado.

**Microsoft Fabric** tiene sentido si la organización está fuertemente integrada con Power BI y el ecosistema Microsoft. Unifica analítica, ingeniería y BI sobre OneLake, pero su propuesta está más atada al entorno Microsoft.

---

## 7. Ventajas y limitaciones

### Ventajas

- **Unificación.** Un solo sistema para ingeniería, analítica y ML reduce la duplicación de datos y los traslados entre plataformas.
- **Formato abierto.** Delta Lake permite leer los datos con otras herramientas y facilita la portabilidad.
- **Escalabilidad y elasticidad.** El cómputo se adapta a la carga y puede escalar a cero.
- **Ecosistema maduro.** Apache Spark, MLflow y Delta Lake son proyectos consolidados y muy usados.
- **Multi-nube.** Funciona sobre AWS, Azure y GCP.

### Limitaciones

- **Costo y opacidad de precios.** El modelo de DBUs es difícil de estimar; sin gobierno de costos, la factura puede crecer rápido. Varios usuarios reportan que el gasto real supera las estimaciones iniciales.
- **Curva de aprendizaje.** Requiere familiaridad con Spark, SQL y conceptos de computación distribuida; para perfiles no técnicos puede resultar abrumador.
- **Complejidad de configuración.** El ajuste de clústeres, permisos y rendimiento exige experiencia; una mala configuración encarece o degrada el servicio.
- **Dependencia del ecosistema.** Aunque los datos son abiertos, muchas funciones (Unity Catalog, Lakebase, Mosaic AI) son propias de Databricks y migrarlas no es trivial.
- **No es la opción más barata para cargas SQL simples.** Para BI pequeño y equipos exclusivamente SQL, alternativas más simples pueden ser más económicas y fáciles de operar.
- **Tiempos de arranque.** Aunque ha mejorado, el inicio de clústeres puede añadir latencia frente a motores puramente serverless.

---

## 8. Cuándo tiene sentido usar Databricks

Databricks encaja bien cuando:

- El equipo mezcla ingeniería de datos, ciencia de datos y analítica.
- Se necesita procesar grandes volúmenes o datos de streaming.
- El *machine learning* es una carga central, no un extra.
- Se quiere un formato de datos abierto y evitar encerrarse en un proveedor.
- La organización usa varias nubes o quiere flexibilidad de nube.

Puede no ser la mejor opción cuando:

- El caso de uso es principalmente BI sobre datos estructurados y el equipo es SQL-first.
- El presupuesto es ajustado y no hay capacidad para gobernar costos.
- Se busca la mínima complejidad operativa.
- El volumen de datos es pequeño y no se necesita Spark.

---

## 9. Conclusión

Databricks es una plataforma potente y muy completa para quien necesita unir ingeniería de datos, analítica y machine learning sobre un almacenamiento abierto. Su arquitectura lakehouse resuelve un problema real: evitar mantener sistemas separados y duplicar datos. Sin embargo, esa potencia tiene un precio en costo y complejidad, y no siempre es la opción más eficiente para cargas analíticas sencillas. Como en casi toda decisión de plataforma, la respuesta depende del equipo, del tipo de trabajo y de la madurez para gobernar el gasto.

---

## Referencias

- Documentación oficial de Databricks: <https://docs.databricks.com>
- Delta Lake: <https://delta.io>
- Lakebase: <https://www.databricks.com/product/lakebase>
- Comparativa Databricks vs. Snowflake: <https://www.databricks.com/databricks-vs-snowflake>
- BigQuery: <https://cloud.google.com/bigquery>
- Microsoft Fabric: <https://learn.microsoft.com/fabric>
