---
title: "03 · Diagramas de persistencia"
layout: default
nav_order: 3
permalink: /persistencia/diagramas/
parent: "02 · Persistencia"
---
# 03 · Diagramas de persistencia: señal, ruido y estabilidad

**Duración sugerida:** 100–120 minutos.

**Requisitos previos:** clases 01 y 02 de este módulo.

**Herramientas:** papel cuadriculado; Python recomendado.

## Qué aprenderás

- Dibujar un diagrama de persistencia a partir de un código de barras.
- Separar los rasgos reales del ruido según su persistencia.
- Distinguir con código una nube con forma de anillo de una nube sin agujero.
- Calcular a mano la distancia de cuello de botella entre dos diagramas pequeños.
- Enunciar el teorema de estabilidad y comprobarlo en una simulación.

## 1. Intuición: lo que dura es lo que importa

Una nube de puntos real tiene ruido: puntos un poco fuera de lugar, huecos por azar entre puntos vecinos. Esos huecos producen agujeros pequeños que nacen y mueren casi en la misma escala. Un agujero real, como el centro de un anillo, nace en cuanto los puntos vecinos se tocan y no muere hasta que la escala alcanza el tamaño del anillo. La idea de la persistencia es tomar en serio los rasgos que duran mucho y desconfiar de los que duran poco.

## 2. El diagrama de persistencia

Un **diagrama de persistencia** dibuja cada barra [b, d) como un punto con coordenadas (b, d). Como un rasgo siempre muere después de nacer, todos los puntos quedan arriba de la diagonal d = b. La distancia vertical de un punto a la diagonal es su persistencia d − b.

Así, el diagrama se lee de un vistazo:

- Los puntos pegados a la diagonal son rasgos efímeros, casi siempre ruido.
- Los puntos lejos de la diagonal son rasgos robustos de la forma.
- Las barras infinitas se dibujan sobre una línea horizontal arriba de todo.

El código de barras y el diagrama contienen la misma información; el diagrama es más cómodo para comparar.

## 3. Ejemplo: un anillo y un disco

Toma 30 puntos alrededor de un círculo de radio 1, cada uno movido hacia adentro o hacia afuera hasta 0.25, y otros 30 puntos repartidos al azar dentro de un disco del mismo tamaño. A simple vista, con tanto ruido, no siempre es evidente cuál es cuál. Las barras de dimensión 1 lo dicen sin dudas:

| Nube | Barra más larga | Siguiente |
|---|---|---|
| anillo | [0.53, 1.53), persistencia 1.00 | [0.44, 0.52), persistencia 0.08 |
| disco | [0.55, 0.84), persistencia 0.29 | [0.49, 0.58), persistencia 0.08 |

El anillo tiene un rasgo que dura una unidad completa, unas doce veces más que el siguiente. El disco tiene solo rasgos cortos. Fíjate en que la barra larga del anillo muere cerca de 1.5: es la escala en la que los puntos de lados opuestos del anillo, a unos 2 de distancia, quedan unidos a través de triángulos que rellenan el centro.

## 4. Distancia entre diagramas

Para comparar dos diagramas se empareja cada punto de uno con un punto del otro o con la diagonal, que absorbe los rasgos que solo están en un diagrama. El costo de emparejar (b, d) con (b′, d′) es el mayor de los cambios en las dos coordenadas; el costo de mandar un punto a la diagonal es la mitad de su persistencia. La **distancia de cuello de botella** es el costo del peor par en el mejor emparejamiento.

$$
d_B(D_1, D_2) = \min_{\gamma} \; \max_{p \in D_1} \lVert p - \gamma(p) \rVert_\infty
$$

Aquí $$\gamma$$ recorre los emparejamientos posibles y $$\lVert (a, b) \rVert_\infty = \max(\lvert a \rvert, \lvert b \rvert)$$.

Ejemplo a mano: el diagrama A tiene un solo punto, (0.5, 1.5), y el B tiene dos, (0.6, 1.4) y (0.7, 0.8).

- Emparejar (0.5, 1.5) con (0.6, 1.4) cuesta 0.1.
- El punto (0.7, 0.8) va a la diagonal con costo 0.1 / 2 = 0.05.
- El peor par cuesta 0.1, y ningún otro emparejamiento es mejor, así que la distancia es 0.1.

## 5. Estabilidad

El resultado que hace confiable a la homología persistente es el **teorema de estabilidad**: si los datos cambian poco, el diagrama cambia poco. Para Vietoris–Rips, si mueves cada punto como mucho una distancia δ, cada distancia entre pares cambia como mucho 2δ, el valor de cada símplice también, y la distancia de cuello de botella entre los diagramas es como mucho 2δ.

$$
\lVert x_i - y_i \rVert \le \delta \text{ para todo } i \quad \Longrightarrow \quad d_B\big(\mathrm{Dgm}(X), \mathrm{Dgm}(Y)\big) \le 2\delta
$$
 El ruido pequeño solo puede mover un poco los puntos del diagrama o crear puntos cerca de la diagonal; nunca puede crear ni borrar un rasgo de persistencia grande. El módulo 04 demuestra el teorema y lo usa para comparar datos reales.

## 6. Ejemplo en Python sin dependencias

`filtracion_rips` y `persistencia` son las de la clase anterior, sin los comentarios.

```python
import math
import random
from itertools import combinations

def distancia(p, q):
    return math.sqrt(sum((a - b) ** 2 for a, b in zip(p, q)))

def filtracion_rips(puntos, eps_max, dim_max=2):
    n = len(puntos)
    d = [[distancia(puntos[i], puntos[j]) for j in range(n)] for i in range(n)]
    lista = [(0.0, (i,)) for i in range(n)]
    for k in range(2, dim_max + 2):
        for s in combinations(range(n), k):
            valor = max(d[i][j] for i, j in combinations(s, 2))
            if valor <= eps_max:
                lista.append((valor, s))
    lista.sort(key=lambda par: (par[0], len(par[1]), par[1]))
    return lista

def persistencia(filtracion):
    indice = {s: i for i, (_, s) in enumerate(filtracion)}
    columnas = []
    for _, s in filtracion:
        col = 0
        if len(s) > 1:
            for cara in combinations(s, len(s) - 1):
                col |= 1 << indice[cara]
        columnas.append(col)
    dueno, barras, pareado = {}, [], set()
    for j in range(len(columnas)):
        col = columnas[j]
        while col and (col.bit_length() - 1) in dueno:
            col ^= columnas[dueno[col.bit_length() - 1]]
        columnas[j] = col
        if col:
            i = col.bit_length() - 1
            dueno[i] = j
            pareado.update((i, j))
            if filtracion[j][0] > filtracion[i][0]:
                barras.append((len(filtracion[i][1]) - 1, filtracion[i][0], filtracion[j][0]))
    dim_top = max(len(s) for _, s in filtracion) - 1
    for i, (valor, s) in enumerate(filtracion):
        if i not in pareado and len(s) - 1 < dim_top:
            barras.append((len(s) - 1, valor, math.inf))
    return sorted(barras)

def barras_h1(puntos, eps_max=2.5):
    barras = [(n, m) for dim, n, m in persistencia(filtracion_rips(puntos, eps_max)) if dim == 1]
    return sorted(barras, key=lambda b: b[1] - b[0], reverse=True)

random.seed(2)
circulo = []
for k in range(30):
    a = 2 * math.pi * k / 30 + random.uniform(-0.1, 0.1)
    r = 1 + random.uniform(-0.25, 0.25)
    circulo.append((r * math.cos(a), r * math.sin(a)))

disco = []
while len(disco) < 30:
    p = (random.uniform(-1.15, 1.15), random.uniform(-1.15, 1.15))
    if math.hypot(*p) <= 1.15:
        disco.append(p)

for nombre, puntos in [("círculo", circulo), ("disco", disco)]:
    barras = barras_h1(puntos)
    print(nombre, len(barras), "barras; las más largas:",
          [(round(n, 2), round(m, 2), round(m - n, 2)) for n, m in barras[:3]])
# círculo 3 barras; las más largas: [(0.53, 1.53, 1.0), (0.44, 0.52, 0.08), (0.47, 0.47, 0.0)]
# disco 3 barras; las más largas: [(0.55, 0.84, 0.29), (0.49, 0.58, 0.08), (0.59, 0.6, 0.01)]

delta = 0.05
movido = [(x + random.uniform(-delta, delta) / math.sqrt(2),
           y + random.uniform(-delta, delta) / math.sqrt(2)) for x, y in circulo]
(n1, m1), (n2, m2) = barras_h1(circulo)[0], barras_h1(movido)[0]
print("barra larga:", round(n1, 3), round(m1, 3), "->", round(n2, 3), round(m2, 3))
print("cambio máximo:", round(max(abs(n1 - n2), abs(m1 - m2)), 3), "<= 2 * delta =", 2 * delta)
# barra larga: 0.529 1.526 -> 0.51 1.516
# cambio máximo: 0.019 <= 2 * delta = 0.1
```

Al mover cada punto como mucho 0.05, los extremos de la barra larga cambiaron menos de 0.02, dentro del límite de 0.1 que garantiza el teorema. En la práctica el cambio suele ser mucho menor que el límite.

## 7. Ejercicios

1. Dibuja el diagrama de persistencia de dimensión 0 del rectángulo de la clase anterior. ¿Dónde pones la barra infinita?
2. Calcula la distancia de cuello de botella entre A = {(0, 2)} y B = {(0.3, 1.6)}.
3. Calcula la distancia entre A = {(0, 2), (1, 1.2)} y B = {(0, 2.1)}.
4. En el código, cambia el ruido del anillo a 0.45. ¿Sigue siendo clara la barra larga? ¿Por qué es de esperar que deje de serlo?
5. Si mueves cada punto de una nube como mucho 0.1, ¿puede desaparecer un rasgo de persistencia 0.5? ¿Y uno de persistencia 0.3?
6. Un compañero propone usar el número de barras de dimensión 1 para decidir si una nube tiene agujeros. ¿Por qué es mala idea?

## 8. Respuestas razonadas

1. Tres puntos de dimensión 0: (0, 1) dos veces y (0, 2). Todos están sobre el eje vertical porque las piezas nacen en 0. La barra infinita se dibuja como un punto en (0, ∞), sobre una línea horizontal arriba del diagrama.
2. Emparejarlos cuesta el mayor de 0.3 y 0.4, es decir 0.4. Mandar los dos a la diagonal costaría el mayor de 1 y 0.65, que es peor. La distancia es 0.4.
3. (0, 2) con (0, 2.1) cuesta 0.1, y (1, 1.2) a la diagonal cuesta 0.1. La distancia es 0.1.
4. Con ruido de 0.45, algunos puntos quedan a 0.55 del centro y otros a 1.45; el anillo se vuelve tan ancho que se parece a un disco con un hueco pequeño. Con la misma semilla, la barra larga baja a [0.69, 1.18), persistencia 0.49, y la siguiente sube a 0.23: sigue destacando, pero mucho menos. Con ruidos todavía mayores se confunde con las demás. El teorema de estabilidad no lo impide: el cambio de los datos ya no es pequeño comparado con el tamaño del agujero.
5. Con δ = 0.1, el diagrama se mueve como mucho 0.2. Un rasgo de persistencia 0.5 tiene que mandarse a la diagonal con costo 0.25 para desaparecer, más de 0.2, así que no puede desaparecer. Uno de persistencia 0.3 cuesta 0.15, menos que 0.2, así que sí podría.
6. Porque el ruido produce muchas barras cortas. Contar barras mezcla los rasgos reales con el ruido; lo que distingue a un agujero real es la **persistencia**, no la existencia de una barra.

## 9. Conexión con la investigación

El teorema de estabilidad fue demostrado por Cohen-Steiner, Edelsbrunner y Harer en 2007, y es la razón por la que la homología persistente se usa con datos reales. En neurociencia, la aplicación más conocida es la de las neuronas de dirección de la cabeza: Chaudhuri, Gerçek, Pandey, Peyrache y Fiete mostraron en 2019 que la actividad conjunta de esas neuronas, aun durante el sueño, forma un anillo, con una barra de dimensión 1 que se separa claramente del ruido. Gardner y colaboradores encontraron en 2022 un toro en la actividad de las células de rejilla, con dos barras largas de dimensión 1 y una de dimensión 2. El módulo 07 de este curso reproduce esos análisis.

## Recursos para profundizar

**Gratuitos**

- [Ghrist, *Barcodes: the persistent topology of data*](https://www.ams.org/journals/bull/2008-45-01/S0273-0979-07-01191-3/) — introduce los códigos de barras y la idea de separar la señal del ruido (inglés).
- [Otter, Porter, Tillmann, Grindrod y Harrington, *A roadmap for the computation of persistent homology*](https://arxiv.org/abs/1506.08903) — incluye los diagramas de persistencia y las distancias entre ellos (inglés).

**Libro comercial opcional**

- [Edelsbrunner y Harer, *Computational Topology: An Introduction*](https://bookstore.ams.org/mbk-69) — el capítulo VIII trata la estabilidad de los diagramas (inglés).
