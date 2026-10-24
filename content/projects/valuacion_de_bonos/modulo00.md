---
title: Tasas de interés, inflación y política monetaria
date: 2026-10-09
order: 1
---

# Tasas de interés, inflación y política monetaria

## Vocabulario
 
 A continuación, se detalla el vocabulario que será de utilidad en lo que se verá.

| **Término** | **Significado** |
|---|---|
| **Precio** | Cantidad de dinero que se paga por un bien o servicio. |
| **Nivel de precios** | Promedio ponderado de los precios de una canasta de bienes. Se resume en un índice. |
| **Inflación** | Aumento sostenido y generalizado del nivel de precios. Es una tasa de cambio del índice, no el nivel. |
| **Poder adquisitivo** | Cuántos bienes alcanzas a comprar con una cantidad de dinero. Sube cuando bajan los precios y baja cuando suben. |
| **Tasa de interés** | Precio de usar dinero ajeno durante un periodo, expresado como porcentaje del monto. |
| **Principal (capital)** | Monto prestado o invertido al inicio. |
| **Banco central** | Institución que controla la moneda y la política monetaria. En México, el Banco de México ([**Banxico**](https://www.banxico.org.mx/)). |
| **Política monetaria** | Conjunto de decisiones del banco central sobre la cantidad de dinero y las tasas de interés para cumplir su mandato. |
| **Mercado de dinero** | Mercado de instrumentos de deuda de corto plazo (hasta un año aproximadamente). Los Cetes pertenecen aquí. |
| **Rendimiento** | Ganancia de una inversión expresada como porcentaje. Para un bono, la tasa que resume lo que ganas si lo compras hoy a su precio actual. |
 
---

## Oferta y demanda

En un mercado, el precio de un bien se ajusta hasta que la cantidad que los compradores quieren (demanda) la cual coincide con lo que los vendedores ofrecen (oferta). Si hay más demanda que oferta, el precio sube; si hay más oferta que demanda, baja. 

Lo mismo ocurre con el dinero, donde lo que se intercambia es "dinero de hoy por dinero de mañana", para esto es necesario comprender lo siguiente:
- **Oferta de fondos**: Quienes ahorran o tienen excedentes (familias, empresas, bancos, fondos de pensión).
- **Demanda de fondos**: Quienes quieren gastar o invertir más de lo que tienen (empresas que financian proyectos, familias que compran una casa, el gobierno que busca pagar deudas).
- **Precio de ese intercambio**: La tasa de interés.

Si la demanda de crédito sube y la oferta de ahorro no cambia, la tasa sube. Si el ahorro abunda, la tasa baja. 

Un **bono** es una promesa de pagos futuros. Cuando mucha gente quiere comprar ese bono, su precio sube. Pero dado que los pagos prometidos son fijos, pagar más por los mismos flujos significa ganar menos por peso invertido, i.e., el rendimiento baja. 

> **Precio de un bono y su rendimiento se mueven en sentido contrario.**

Podemos formalizarlo de la siguiente manera:

Sea $D(i)$ la demanda de fondos prestables y $S(i)$ la oferta, ambas como funciones de la tasa $i$. La tasa de equilibrio $i^*$ cumple:
$$
D(i^*) = S(i^*)
$$
Con $D$ decreciente en $i$ (a mayor costo, menos gente pide prestado) y $S$ creciente en $i$ (a mayor pago, más gente ahorra).

Hay que tener en cuenta que hay ciertas limitaciones, pues: 
- Lo anterior es un modelo de equilibrio parcial, esto es, toma otras variables (ingreso, expectativas, riesgo) como fijas. 
- Además, no existe una sola tasa, pues hay una tasa por plazo, por emisor y por nivel de riesgo (se verá como curva y como diferencial de crédito).
- De igual forma hay que considerar que el banco central interviene directamente en el mercado, así que la tasa a corto plazo no es solo resultado del libre mercado. 

## Inflación

Si hoy una canasta de consumo cuesta 1,000 pesos y dentro de un año cuesta 1,040, la inflación anual fue de 4 %. Con los mismos 1,000 pesos, un año después compras menos. Por eso la inflación es relevante para cualquier inversión, pues ganar 5 % nominal con 4 % de inflación significa que tu poder adquisitivo creció apenas al rededor de 1%. 

Ahora, veamos cómo es que se mide en México:
- Institución: [INEGI](https://www.inegi.org.mx/) (Instituto Nacional de Estadística y Geografía).
- Indicador: Índice Nacional de Precios al Consumidor (**INPC**), que sigue el costo de una canasta representativa de bienes y servicios que consumen los hogares. 
- Publicación: Quincenal y mensual. El INEGI actualiza la base del índice de forma periódica.
- Inflación general (headline): Variación del INPC completo.
- Inflación subyacente (core): Excluye componentes muy volátiles (por ejemplo, ciertos productos agropecuarios, energéticos y tarifas del gobierno). Sirve para ver la tendencia de fondo y es muy vigilada por Banxico.

Se puede formalizar de la siguiente manera:

Sea $P_t$ el INPC en el mes $t$. La inflación anual es:
$$
\pi_t = \frac{P_t}{P_{t-12}} - 1
$$
donde $P_{t-12}$ es el mismo mes pero del año anterior.
Además, la inflación mensual es:
$$
\pi_t^m = \frac{P_t}{P_{t-1}} - 1
$$ 
La mensual anualizada (que responde a la pregunta ¿Qué inflación anual se obtendría si la tasa de inflación mensual observada se repitiera durante los próximos 12 meses?), usada para ver la tendencia reciente, es:
$$
(1 + \pi_t^m)^{12} - 1
$$

En este caso, se tienen las siguientes limitaciones:
- El INPC es el costo de una canasta promedio. La inflación personal puede diferir bastante. 
- Los índices tienen sesgos de medición conocidos (cambios de calidad, sustitución de productos)
- Es un dato con rezago, i.e., se conoce después de que ocurrió.

## Tasa nominal, tasa real y la ecuación de Fisher

- **Tasa nominal $i$:** La que se ve publicada. Mide el crecimiento del dinero. 
- **Tasa real $r$:** Crecimiento del poder adquisitivo. Es lo que realmente ganas después de descontar la inflación.

Si inviertes 100 al 10 % nominal, recibes 110. Si la inflación fue 6 %, lo que antes costaba 100 ahora cuesta 106, así que tu poder adquisitivo subió $110/106 - 1 \approx 3.77\%$, no 10 %.

Veamos ahora la **relación exacta de Fisher:**
$$
1 + i = (1 + r)(1 + \pi) \ \Rightarrow \ r = \frac{1 + i}{1 + \pi} - 1
$$
Donde podemos usar la siguiente aproximación para tasas pequeñas $r \approx i - \pi$.

Hay dos versiones de $\pi$:
- **Ex post:** La inflación que realmente ocurrió. Solo se conoce después.
- **Ex ante:** La inflación esperada al momento de decidir. Es la relevante para quien invierte hoy, pero no se observa directamente. 

$$
r_t^{ex \ ante} = \frac{1+i_t}{1+\mathbb{E}_t[\pi]} - 1
$$

donde $r_t^{ex \ ante}$ es la tasa de interés real esperada en el periodo $t$ (el periodo en el que se toma la decisión financiera, por ejemplo, el mes actual), $i_t$ es la tasa de interés nominal correspondiente al periodo $t$ (el rendimiento expresado sin descontar la inflación), $\pi$ es la tasa de inflación (la esperada no la que ya ocurrió), $\mathbb{E}_t[\pi]$ es la expectativa de inflación formada en el momento $t$, donde $\mathbb{E}$ es la esperanza matemática.

En este caso, las limitaciones a las que nos enfrentamos son:
- La inflación esperada no se observa, sino que se estima con encuestas (por ejemplo, la encuesta de expectativas de especialistas que publica Banxico) o con instrumentos de mercado.
- La aproximación $r \approx i - \pi$ se deteriora cuando las tasas son altas.
- La tasa real de "equilibrio" ($r^*$) es una construcción teórica que no se observa y se estima con modelos.

## Política monetaria y Banxico

El mandato constitucional de Banxico es procurar la estabilidad del poder adquisitivo de la moneda nacional. En la práctica opera con un régimen de objetivos de inflación: una meta de 3 % anual con un intervalo de variabilidad de más o menos un punto porcentual. A día de hoy (2026-10-09), la inflación se mantiene en un 3.45 %.

Banxico fija una tasa objetivo para la tasa de interés interbancaria a un día (el costo al que los bancos se prestan entre sí de un día para otro). Las decisiones las toma la Junta de Gobierno en un calendario de anuncios publicado con anticipación.

Cuando Banxico cambia la tasa objetivo, el efecto se propaga por varios canales:
- Tasas de mercado: Las tasas de corto plazo (Cetes de 28 días, TIIE) se ajustan casi de inmediato, mientras que las de largo plazo reaccionan según las expectativas sobre la politica futura.
- Crédito: Préstamos más caros reducen el gasto en consumo e inversión, lo que enfría la demanda y, con rezago, la inflación.
- Tipo de cambio: Mayores tasas relativas a las de otros países tienden a atraer capital, lo que puede apreciar el peso y abaratar bienes importados.
- Expectativas: Si la gente cree que el banco central cumplirá su meta, las expectativas de inflación se anclan y los precios y salarios se ajustan con más moderación. Este canal es central en el esquema moderno. 
- Precio de los activos: Tasas más altas reducen el valor presente de flujos futuros, y por eso los bonos existentes bajan de precio.

Podemos pensar en el siguiente flujo:

**Alza de tasa objetivo $\rightarrow$ Condiciones financieras más restrictivas $\rightarrow$ Menor demanda $\rightarrow$ Menor presión inflacionaria**

John Taylor propuso en 1993 una regla descriptiva de cómo un banco central podría fijar su tasa, que es:
$$
i_t = r^* + \pi_t + \alpha (\pi_t - \pi^*) + \beta y_t
$$
donde $\pi^*$ es la meta de inflación, $y_t$ es la brecha del producto (i.e. qué tan por encima o por debajo está la economía de su capacidad) y $\alpha, \beta > 0$.

Cabe aclarar que esto es una regla de referencia y no el modelo que utiliza Banxico.

Podemos implementar lo anterior en python de la siguiente forma:

```python
def fisher_real(i_nominal, inflacion):
    """Tasa real exacta (ecuación de Fisher)"""
    return (1 + i_nominal) / (a + inflacion) - 1

def taylor(r_star, inflacioon, meta, brecha, alpha = 0.5, beta = 0.5):
    """Tasa sugerida por una regla de Taylor"""
    return r_star + inflacion + alpha * (inflacion - meta) + beta * brecha
    
print(fisher_real(0.10, 0.06))          # ≈ 0.0377
print(taylor(0.02, 0.05, 0.03, 0.0))    # 0.02 + 0.05 + 0.5*0.02 = 0.08
```

Lo anterior cuenta con algunas limintaciones, como lo son:
- La relación entre tasas e inflación opera con rezagos largos y variables. No hay un botón de efecto inmediato.
- Los canales dependen de las expectativas, que cambian con la credibilidad del banco central. 
- México es una economía abierta, i.e., la política de la Reserva Federal de EE. UU. y los flujos de capital influyen mucho en el tipo de cambio y en las tasas de largo plazo. Banxico no lo decide de forma aislada.
- La regla de Taylor requiere estimar $r^*$ y la brecha del producto, los cuales no son observables. Esto provoca que distintas estimaciones den reglas muy distintas.

