---
title: "03 · Diagramas de persistencia"
layout: default
nav_order: 3
permalink: /persistencia/diagramas/
parent: "02 · Persistencia"
---
# 03 · Diagramas de persistencia: señal, ruido y estabilidad

**Duración sugerida:** 3 a 4 horas, repartidas en dos sesiones. La primera puede cubrir las secciones 1 a 6 y la segunda la lectura y las secciones 8 a 11.

**Requisitos previos:** clases 01 y 02 de este módulo.

**Herramientas:** papel cuadriculado; Python recomendado.

## Cómo leer esta clase

Las secciones 1 a 6 presentan el diagrama de persistencia, la distancia de cuello de botella y el teorema de estabilidad, con una simulación que distingue un anillo de un disco. Haz a mano el ejemplo de la sección 4 antes de seguir. La sección 7 es una lectura de Adrien-Marie Legendre, de 1805, sobre cómo repartir los errores de medición, que plantea el mismo dilema que aparece al comparar diagramas: vigilar el peor error o la suma de todos. Las secciones 8 a 11 completan el cuadro: las distancias de Wasserstein, la idea de la prueba del teorema de estabilidad, qué hacer con los datos atípicos y cómo se hace estadística con diagramas. Al final hay diez ejercicios con respuestas razonadas.

## Qué aprenderás

- Dibujar un diagrama de persistencia a partir de un código de barras.
- Separar los rasgos reales del ruido según su persistencia.
- Distinguir con código una nube con forma de anillo de una nube sin agujero.
- Calcular a mano la distancia de cuello de botella entre dos diagramas pequeños.
- Enunciar el teorema de estabilidad y comprobarlo en una simulación.
- Leer el texto de Legendre sobre los mínimos cuadrados y reconocer en él los dos criterios para comparar diagramas.
- Calcular distancias de Wasserstein entre diagramas pequeños y saber cuándo eligen distinto que la de cuello de botella.
- Explicar de dónde sale el factor 2 en el teorema de estabilidad.
- Reconocer el efecto de un dato atípico en el diagrama y conocer tres remedios.
- Nombrar las herramientas para promediar y comparar grupos de diagramas.

## 1. Intuición: lo que dura es lo que importa

Una nube de puntos real tiene ruido: puntos un poco fuera de lugar, huecos por azar entre puntos vecinos. Esos huecos producen agujeros pequeños que nacen y mueren casi en la misma escala. Un agujero real, como el centro de un anillo, nace en cuanto los puntos vecinos se tocan y no muere hasta que la escala alcanza el tamaño del anillo. La idea de la persistencia es tomar en serio los rasgos que duran mucho y desconfiar de los que duran poco.

Esta regla tiene un parentesco antiguo con la teoría de los errores de medición. Los astrónomos del siglo XVIII ya sabían que una observación aislada puede engañar y que lo confiable es lo que se repite. La persistencia aplica la misma desconfianza a lo largo de las escalas en lugar de a lo largo de las observaciones: un agujero que aparece en una sola escala es como una medición aislada, y uno que se mantiene en muchas es como un resultado confirmado. La lectura de la sección 7 vuelve sobre esta herencia.

## 2. El diagrama de persistencia

Un **diagrama de persistencia** dibuja cada barra [b, d) como un punto con coordenadas (b, d). Como un rasgo siempre muere después de nacer, todos los puntos quedan arriba de la diagonal d = b. La distancia vertical de un punto a la diagonal es su persistencia d − b.

Así, el diagrama se lee de un vistazo:

- Los puntos pegados a la diagonal son rasgos efímeros, casi siempre ruido.
- Los puntos lejos de la diagonal son rasgos robustos de la forma.
- Las barras infinitas se dibujan sobre una línea horizontal arriba de todo.

El código de barras y el diagrama contienen la misma información; el diagrama es más cómodo para comparar.

Hay una diferencia práctica entre las dimensiones. En dimensión 0, todas las piezas nacen en la escala 0 para Vietoris–Rips, así que sus puntos quedan sobre el eje vertical, y lo único que importa es su altura. En dimensión 1 y mayores, los puntos se reparten por todo el triángulo superior, y su posición dice dos cosas a la vez: a qué escala aparece el agujero, que da una idea de qué tan separados están los puntos que lo rodean, y a qué escala se tapa, que da una idea de su tamaño. Dos agujeros con la misma persistencia pero con nacimientos muy distintos son rasgos de escalas distintas, y el diagrama los separa aunque el código de barras ordenado por largo los ponga juntos.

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

La diagonal es lo que permite comparar diagramas con distinto número de puntos. Sin ella, un diagrama con un rasgo de ruido de más quedaría infinitamente lejos de uno sin él. Con ella, el rasgo de ruido se empareja con la diagonal, que es como decir que ese rasgo "casi no existe", y el costo es pequeño porque su persistencia es pequeña. Por eso la distancia de cuello de botella es indiferente a los puntos cercanos a la diagonal y muy sensible a los lejanos, que es justo lo que se quiere.

## 5. Estabilidad

El resultado que hace confiable a la homología persistente es el **teorema de estabilidad**: si los datos cambian poco, el diagrama cambia poco. Para Vietoris–Rips, si mueves cada punto como mucho una distancia δ, cada distancia entre pares cambia como mucho 2δ, el valor de cada símplice también, y la distancia de cuello de botella entre los diagramas es como mucho 2δ.

$$
\lVert x_i - y_i \rVert \le \delta \text{ para todo } i \quad \Longrightarrow \quad d_B\big(\mathrm{Dgm}(X), \mathrm{Dgm}(Y)\big) \le 2\delta
$$
 El ruido pequeño solo puede mover un poco los puntos del diagrama o crear puntos cerca de la diagonal; nunca puede crear ni borrar un rasgo de persistencia grande. El módulo 04 demuestra el teorema y lo usa para comparar datos reales.

La consecuencia práctica se puede decir con números. Si sabes que tu instrumento mide cada punto con un error de a lo más δ, entonces todo punto del diagrama con persistencia mayor que 4δ corresponde a un rasgo que también está en la nube sin errores, porque para hacerlo desaparecer habría que mandarlo a la diagonal con un costo mayor que 2δ. Los puntos con persistencia menor que 4δ pueden ser ruido o no, y el diagrama solo no lo decide. La sección 9 muestra de dónde sale el factor 2.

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

## 7. Lectura: Legendre y los errores extremos

**Contexto.** En 1805 Adrien-Marie Legendre publicó en París un libro sobre cómo calcular la órbita de un cometa a partir de unas cuantas observaciones. Al final añadió un apéndice de cuatro páginas, "Sur la Méthode des moindres quarrés", que es la primera exposición impresa del método de mínimos cuadrados. Carl Friedrich Gauss afirmó después que lo usaba desde 1795, y la disputa sobre la prioridad duró décadas. El problema de Legendre es el de cualquier persona que mide: hay más ecuaciones que incógnitas, ninguna solución las cumple todas, y hay que decidir cómo repartir el error. Para elegir, Legendre compara dos criterios, mantener pequeños los errores extremos o mantener pequeña la suma de sus cuadrados, que son exactamente las dos maneras de medir la distancia entre diagramas que verás en esta clase.

> En la mayor parte de las cuestiones en que se trata de sacar de las medidas dadas por la observación los resultados más exactos que puedan ofrecer, se llega casi siempre a un sistema de ecuaciones de la forma E = a + bx + cy + fz + etc., en las que a, b, c, f, etc. son coeficientes conocidos, que varían de una ecuación a otra, y x, y, z, etc. son incógnitas que hay que determinar con la condición de que el valor de E se reduzca, en cada ecuación, a una cantidad nula o muy pequeña.
>
> Si se tienen tantas ecuaciones como incógnitas x, y, z, etc., no hay ninguna dificultad para determinarlas, y se pueden hacer los errores E absolutamente nulos. Pero lo más frecuente es que el número de ecuaciones sea mayor que el de incógnitas, y es imposible anular todos los errores.
>
> En esta circunstancia, que es la de la mayoría de los problemas físicos y astronómicos en que se busca determinar algunos elementos importantes, entra necesariamente algo de arbitrario en la distribución de los errores, y no debe esperarse que todas las hipótesis lleven exactamente a los mismos resultados; pero hay que procurar sobre todo que los errores extremos, sin atender a sus signos, queden encerrados en los límites más estrechos que sea posible.
>
> De todos los principios que se pueden proponer con este fin, pienso que no hay ninguno más general, más exacto, ni de aplicación más fácil que el que hemos usado en las investigaciones anteriores, y que consiste en hacer mínima la suma de los cuadrados de los errores. Por este medio se establece entre los errores una especie de equilibrio que, impidiendo que los extremos prevalezcan, es muy apropiado para dar a conocer el estado del sistema más próximo a la verdad.
>
> […]
>
> Si después de haber determinado todas las incógnitas x, y, z, etc., se sustituyen sus valores en las ecuaciones propuestas, se conocerán los diversos errores E, E′, E″, etc. a que da lugar el sistema, y que no pueden reducirse sin aumentar la suma de sus cuadrados. Si entre estos errores hay algunos que se juzgan demasiado grandes para ser admitidos, entonces se rechazarán las ecuaciones que produjeron esos errores, como procedentes de experiencias demasiado defectuosas, y se determinarán las incógnitas por medio de las ecuaciones restantes, que entonces darán errores mucho menores.
>
> […]
>
> Se ve, pues, que el método de los mínimos cuadrados da a conocer, en cierto modo, el centro alrededor del cual vienen a colocarse todos los resultados que da la experiencia, de manera que se aparten de él lo menos posible.
>
> — Adrien-Marie Legendre, "Sur la Méthode des moindres quarrés", apéndice de *Nouvelles méthodes pour la détermination des orbites des comètes*, París, Courcier, 1805, pp. 72–75 (traducción propia desde el francés)

**Preguntas guía.**

1. Legendre menciona dos objetivos: que los errores extremos queden en los límites más estrechos posibles, y que la suma de los cuadrados sea mínima. ¿Cuál de los dos es el que usa la distancia de cuello de botella de la sección 4?
2. ¿Por qué dice que la suma de cuadrados "impide que los extremos prevalezcan", si el criterio de los extremos parecería hacerlo mejor? Piensa en qué pasa con los demás errores cuando solo vigilas el mayor.
3. En el emparejamiento de dos diagramas, ¿qué juega el papel de las "ecuaciones" y qué el de los "errores"?
4. Legendre propone rechazar las ecuaciones con errores demasiado grandes. ¿Qué sería, en una nube de puntos, una "experiencia demasiado defectuosa", y qué le hace al diagrama de persistencia?
5. La última frase habla del "centro alrededor del cual vienen a colocarse todos los resultados". ¿Tiene sentido hablar del promedio de varios diagramas de persistencia?

**Comentario.** Legendre escribe sobre ecuaciones astronómicas, pero su dilema es el mismo que aparece al comparar dos diagramas de persistencia. Emparejar los puntos de un diagrama con los del otro es repartir un error: cada par tiene un costo, y hay que elegir el reparto. Si lo que importa es que ningún par quede muy lejos, el criterio es el de los errores extremos, y da la distancia de cuello de botella: el costo del peor par en el mejor emparejamiento. Si lo que importa es el error total, se suman los costos, o sus cuadrados como quería Legendre, y se obtienen las distancias de Wasserstein de la sección 8.

Ninguno de los dos criterios es el correcto en todos los casos, y Legendre lo dice con franqueza cuando admite que "entra necesariamente algo de arbitrario en la distribución de los errores". El criterio de los extremos es el que tiene el teorema de estabilidad más sencillo, porque un movimiento pequeño de los datos mueve cada punto del diagrama poco, y eso es justamente una cota sobre el peor error. La suma de cuadrados es más sensible a todos los cambios a la vez, y es la que conviene cuando se quiere promediar, como Legendre promediaba observaciones para encontrar su centro de gravedad. La sección 11 muestra que también existe un promedio de diagramas.

El párrafo sobre las experiencias defectuosas anticipa un problema que el teorema de estabilidad no resuelve. El teorema promete que un cambio pequeño en todos los puntos produce un cambio pequeño en el diagrama. Pero un solo punto muy lejos de los demás, un dato equivocado, no es un cambio pequeño, y puede crear un rasgo de persistencia grande que no tiene nada que ver con la forma. La sección 10 lo muestra con el código, y presenta los remedios modernos, que son versiones refinadas del consejo de Legendre de rechazar lo que se aparta demasiado.

## 8. Distancias de Wasserstein

La distancia de cuello de botella solo mira el peor par. Dos diagramas que difieren en un punto por 0.3 y dos que difieren en cien puntos por 0.3 cada uno tienen la misma distancia. Para distinguirlos se suman los costos. La **distancia de Wasserstein de orden q** entre dos diagramas es

$$
W_q(D_1, D_2) = \Big( \min_{\gamma} \sum_{p \in D_1} \lVert p - \gamma(p) \rVert_\infty^{\,q} \Big)^{1/q},
$$

donde, como antes, γ recorre los emparejamientos en los que cada punto va a un punto del otro diagrama o a la diagonal. Con q = 1 se suma el costo de todos los pares; con q = 2 se suman sus cuadrados, como en el método de Legendre. Cuando q crece, la suma queda dominada por el término mayor, y en el límite se recupera la distancia de cuello de botella, que por eso a veces se escribe W∞.

En el ejemplo de la sección 4, el mejor emparejamiento tiene costos 0.1 y 0.05. La distancia de cuello de botella es 0.1, W₁ es 0.1 + 0.05 = 0.15 y W₂ es la raíz de 0.01 + 0.0025, que da 0.112. Las tres coinciden en el emparejamiento óptimo, pero no siempre es así: el ejercicio 8 muestra dos emparejamientos entre los que el cuello de botella y Wasserstein eligen distinto.

El nombre viene de Leonid Vaserstein, que en 1969 estudió una distancia de este tipo entre distribuciones de probabilidad, aunque la idea de fondo, mover una masa de un lugar a otro al menor costo total, se remonta al problema de los terraplenes que Gaspard Monge planteó en 1781. Para diagramas de persistencia, la distancia de Wasserstein también es estable, aunque con condiciones más exigentes: Cohen-Steiner, Edelsbrunner, Harer y Mileyko lo probaron en 2010 para funciones con una regularidad suficiente.

Calcular cualquiera de estas distancias es un problema de **asignación**: emparejar n objetos con n objetos al menor costo. Para diagramas pequeños se pueden probar todos los emparejamientos, pero su número crece como n!, así que para diagramas reales se usa el método húngaro, que Harold Kuhn publicó en 1955 a partir de trabajos de Dénes Kőnig y Jenő Egerváry, o algoritmos de subasta. Los programas modernos, como Hera, combinan estas ideas con estructuras geométricas para calcular la distancia entre diagramas con miles de puntos.

## 9. Por qué el teorema es cierto

La sección 5 enunció el teorema de estabilidad para Vietoris–Rips. La idea de la prueba cabe en pocas líneas y vale la pena verla, porque muestra dónde entra el factor 2.

Supón que cada punto xᵢ de la nube X se mueve a yᵢ, como mucho una distancia δ. Por la desigualdad del triángulo, la distancia entre dos puntos cualesquiera cambia como mucho 2δ: cada uno de los dos extremos aporta δ. Entonces todo símplice que está en VR(X, ε), porque todas sus aristas miden a lo más ε, está también en VR(Y, ε + 2δ), y al revés. Los dos complejos quedan **entrelazados**:

$$
\mathrm{VR}(X, \varepsilon) \subseteq \mathrm{VR}(Y, \varepsilon + 2\delta) \subseteq \mathrm{VR}(X, \varepsilon + 4\delta).
$$

Un ciclo que vive en X entre las escalas b y d tiene una copia en Y que nace a más tardar en b + 2δ y no puede morir antes de d − 2δ, porque si muriera antes, el entrelazamiento lo haría morir en X antes de d. Con este argumento se construye un emparejamiento de los puntos de los dos diagramas en el que ningún par se separa más de 2δ, y los rasgos de persistencia menor que 4δ se pueden mandar a la diagonal. El **teorema de entrelazamiento** de Chazal, Cohen-Steiner, Glisse, Guibas y Oudot, de 2009, hace rigurosa esta construcción para módulos de persistencia en general.

El mismo argumento funciona aunque las nubes no tengan el mismo número de puntos. Si cada punto de X está a menos de h de algún punto de Y, y cada punto de Y a menos de h de algún punto de X, se dice que la **distancia de Hausdorff** entre las nubes es a lo más h, y entonces la distancia de cuello de botella entre sus diagramas es a lo más 2h. Chazal, de Silva y Oudot extendieron el resultado en 2014 a la distancia de Gromov–Hausdorff, que compara espacios métricos que ni siquiera viven en el mismo lugar. Esta versión es la que justifica comparar, por ejemplo, la actividad de dos grupos de neuronas registrados en animales distintos.

## 10. Datos atípicos

El teorema de estabilidad habla de cambios pequeños. Un solo dato equivocado puede ser un cambio grande, y conviene ver qué hace.

Toma la nube del anillo de la sección 6 y agrégale un punto. Si el punto queda lejos, en (3, 0), la barra larga de dimensión 1 no cambia, [0.53, 1.53), pero aparece una barra de dimensión 0 de 0 a 1.79: el punto forma una pieza aparte hasta que la escala alcanza la distancia a su vecino más cercano. En el diagrama de dimensión 0 eso es un punto lejos de la diagonal, que un análisis descuidado tomaría por un grupo real. Si el punto queda en el centro, en (0, 0), pasa algo distinto: el diagrama de dimensión 0 gana una barra más modesta, de 0 a 0.76, y la barra larga de dimensión 1 se acorta a [0.53, 1.02), porque el centro empieza a llenar el agujero en cuanto la escala alcanza su distancia a los puntos del anillo.

En los dos casos la distancia de Hausdorff entre la nube original y la nueva es grande, 1.79 y 0.76, así que el teorema no promete nada, y no hay contradicción. Pero en la práctica los datos casi siempre tienen algunos puntos así, y el problema es real. Hay tres remedios usuales.

- **Rechazar lo aislado:** quitar antes del análisis los puntos que tienen pocos vecinos dentro de cierto radio. Es el consejo de Legendre, con un criterio explícito para decidir qué es "demasiado defectuoso".
- **Filtrar por densidad:** calcular la persistencia solo sobre los puntos de las regiones más densas, o usar una filtración de dos parámetros que combine la escala con la densidad.
- **Cambiar la función:** en lugar de la distancia al conjunto de puntos, usar la **distancia a una medida**, que Chazal, Cohen-Steiner y Mérigot propusieron en 2011. En cada lugar del plano, esa función mide, en promedio, qué tan lejos están los k puntos de la nube más cercanos, en lugar de mirar solo el más cercano, de modo que un punto aislado cuenta poco. La persistencia de esa función es estable frente a una fracción pequeña de datos atípicos, no solo frente a movimientos pequeños.

## 11. Estadística con diagramas

Un diagrama de persistencia resume una nube de puntos. Pero en un experimento real se tienen muchas nubes, una por sujeto, por ensayo o por día, y se quiere comparar grupos. Para eso hacen falta promedios, varianzas y pruebas de hipótesis, y un diagrama no es un vector: es un conjunto de puntos de tamaño variable.

La primera respuesta es la de Legendre: el promedio es el punto que minimiza la suma de cuadrados de las distancias. Katharine Turner, Yuriy Mileyko, Sayan Mukherjee y John Harer mostraron en 2014 que con la distancia W₂ existe ese promedio, llamado **media de Fréchet**, y dieron un algoritmo para aproximarlo. No siempre es único, y calcularlo es lento, pero da un "centro alrededor del cual vienen a colocarse" los diagramas.

La segunda respuesta convierte cada diagrama en un vector y aplica después la estadística de siempre. Los **paisajes de persistencia** de Peter Bubenik, de 2015, reemplazan cada barra por una función en forma de tienda de campaña y las ordenan de mayor a menor; los paisajes se pueden sumar y promediar como funciones ordinarias. Las **imágenes de persistencia** de Henry Adams y sus colaboradores, de 2017, ponen una pequeña campana sobre cada punto del diagrama, pesada por su persistencia, y la discretizan en una cuadrícula de píxeles. Las dos construcciones son estables, y las imágenes son la forma más común de alimentar un modelo de aprendizaje automático con información topológica.

La tercera respuesta decide qué puntos del diagrama son señal. Brittany Fasy y sus colaboradores mostraron en 2014 cómo construir una **banda de confianza** alrededor de la diagonal a partir de submuestras de los datos: los puntos dentro de la banda no se distinguen del ruido con el nivel de confianza elegido, y los de fuera sí. Es la versión estadística de la regla práctica del módulo, desconfiar de lo que dura poco, con un número que dice cuánto es "poco".

## 12. Ejercicios
1. Dibuja el diagrama de persistencia de dimensión 0 del rectángulo de la clase anterior. ¿Dónde pones la barra infinita?
2. Calcula la distancia de cuello de botella entre A = {(0, 2)} y B = {(0.3, 1.6)}.
3. Calcula la distancia entre A = {(0, 2), (1, 1.2)} y B = {(0, 2.1)}.
4. En el código, cambia el ruido del anillo a 0.45. ¿Sigue siendo clara la barra larga? ¿Por qué es de esperar que deje de serlo?
5. Si mueves cada punto de una nube como mucho 0.1, ¿puede desaparecer un rasgo de persistencia 0.5? ¿Y uno de persistencia 0.3?
6. Un compañero propone usar el número de barras de dimensión 1 para decidir si una nube tiene agujeros. ¿Por qué es mala idea?
7. Calcula W₁ y W₂ entre los diagramas A = {(0.5, 1.5)} y B = {(0.6, 1.4), (0.7, 0.8)} de la sección 4. Comprueba que ningún otro emparejamiento da un valor menor.
8. Dos emparejamientos posibles entre los mismos diagramas tienen costos (0.3, 0.3) y (0.1, 0.4). ¿Cuál elige la distancia de cuello de botella? ¿Cuál W₁? ¿Cuál W₂? Relaciónalo con los dos criterios que compara Legendre.
9. Agrega al anillo de la sección 6 un punto en (3, 0) y otro, por separado, en (0, 0). Calcula para cada caso la distancia de Hausdorff con la nube original y las barras más largas de dimensiones 0 y 1. ¿Se cumple en los dos casos la cota de estabilidad con 2h?
10. En la simulación de la sección 6, la barra larga del anillo es [0.529, 1.526) y cada punto se mueve como mucho 0.05. Según el teorema de estabilidad, ¿en qué rectángulo del diagrama debe quedar el punto que le corresponde después del movimiento? ¿Cae ahí el punto que da el código?

## 13. Respuestas razonadas
1. Tres puntos de dimensión 0: (0, 1) dos veces y (0, 2). Todos están sobre el eje vertical porque las piezas nacen en 0. La barra infinita se dibuja como un punto en (0, ∞), sobre una línea horizontal arriba del diagrama.
2. Emparejarlos cuesta el mayor de 0.3 y 0.4, es decir 0.4. Mandar los dos a la diagonal costaría el mayor de 1 y 0.65, que es peor. La distancia es 0.4.
3. (0, 2) con (0, 2.1) cuesta 0.1, y (1, 1.2) a la diagonal cuesta 0.1. La distancia es 0.1.
4. Con ruido de 0.45, algunos puntos quedan a 0.55 del centro y otros a 1.45; el anillo se vuelve tan ancho que se parece a un disco con un hueco pequeño. Con la misma semilla, la barra larga baja a [0.69, 1.18), persistencia 0.49, y la siguiente sube a 0.23: sigue destacando, pero mucho menos. Con ruidos todavía mayores se confunde con las demás. El teorema de estabilidad no lo impide: el cambio de los datos ya no es pequeño comparado con el tamaño del agujero.
5. Con δ = 0.1, el diagrama se mueve como mucho 0.2. Un rasgo de persistencia 0.5 tiene que mandarse a la diagonal con costo 0.25 para desaparecer, más de 0.2, así que no puede desaparecer. Uno de persistencia 0.3 cuesta 0.15, menos que 0.2, así que sí podría.
6. Porque el ruido produce muchas barras cortas. Contar barras mezcla los rasgos reales con el ruido; lo que distingue a un agujero real es la **persistencia**, no la existencia de una barra.
7. Con el emparejamiento de la sección 4, los costos son 0.1 y 0.05, así que W₁ = 0.15 y W₂ es la raíz de 0.0125, unos 0.112. Las alternativas son peores. Emparejar (0.5, 1.5) con (0.7, 0.8) cuesta 0.7 y obliga a mandar (0.6, 1.4) a la diagonal con costo 0.4. Mandar los tres puntos a la diagonal cuesta 0.5, 0.4 y 0.05. En los dos casos tanto la suma como la suma de cuadrados son mucho mayores.
8. El cuello de botella compara el peor par: 0.3 contra 0.4, y elige el primero. W₁ compara las sumas: 0.6 contra 0.5, y elige el segundo. W₂ compara las raíces de las sumas de cuadrados: 0.424 contra 0.412, y también elige el segundo. El primero es el criterio de Legendre de encerrar los errores extremos en los límites más estrechos; el segundo es el de la suma de cuadrados, que acepta un error mayor a cambio de que los demás sean pequeños.
9. Con el punto en (3, 0), la distancia de Hausdorff es 1.79, la del punto nuevo a su vecino más cercano. La barra larga de dimensión 1 no cambia, y aparece una barra de dimensión 0 de 0 a 1.79. Con el punto en (0, 0), la distancia de Hausdorff es 0.76; la barra larga de dimensión 1 pasa de [0.53, 1.53) a [0.53, 1.02), y aparece una barra de dimensión 0 de 0 a 0.76. En los dos casos el cambio del diagrama es menor que 2h, 3.57 y 1.52 respectivamente, así que la cota se cumple, pero es tan amplia que no sirve para decidir si el agujero sigue ahí.
10. Con δ = 0.05, cada coordenada del punto puede moverse como mucho 2δ = 0.1, siempre que el punto no se empareje con la diagonal, lo que no puede pasar porque su persistencia, casi 1, es mucho mayor que 4δ. El rectángulo es [0.429, 0.629] para el nacimiento y [1.426, 1.626] para la muerte. El código da (0.51, 1.516), dentro del rectángulo y mucho más cerca del centro que del borde.

## 14. Conexión con la investigación
El teorema de estabilidad fue demostrado por Cohen-Steiner, Edelsbrunner y Harer en 2007, y es la razón por la que la homología persistente se usa con datos reales. En neurociencia, la aplicación más conocida es la de las neuronas de dirección de la cabeza: Chaudhuri, Gerçek, Pandey, Peyrache y Fiete mostraron en 2019 que la actividad conjunta de esas neuronas, aun durante el sueño, forma un anillo, con una barra de dimensión 1 que se separa claramente del ruido. Gardner y colaboradores encontraron en 2022 un toro en la actividad de las células de rejilla, con dos barras largas de dimensión 1 y una de dimensión 2. El módulo 07 de este curso reproduce esos análisis.

Las herramientas de la sección 11 son las que permiten pasar de un solo diagrama a un estudio con muchos sujetos. En neuroimagen, por ejemplo, se han comparado los diagramas de las redes de conectividad cerebral de grupos de pacientes y de controles usando paisajes de persistencia y pruebas de permutación, y en la clasificación de señales de electroencefalograma las imágenes de persistencia se usan como una característica más junto a las de frecuencia. En todos estos trabajos la pregunta de Legendre reaparece: qué distancia usar, cuánto pesan los extremos y qué datos se descartan antes de empezar.

## Recursos para profundizar

**Texto completo de la lectura (gratuito, dominio público)**

- [Legendre, "Sur la Méthode des moindres quarrés" (1805), en la colección de historia de la estadística de la Universidad de York](https://www.york.ac.uk/depts/maths/histstat/legendre2.pdf) — el apéndice completo en francés, en una transcripción moderna.

**Gratuitos**

- [Ghrist, *Barcodes: the persistent topology of data*](https://www.ams.org/journals/bull/2008-45-01/S0273-0979-07-01191-3/) — introduce los códigos de barras y la idea de separar la señal del ruido (inglés).
- [Otter, Porter, Tillmann, Grindrod y Harrington, *A roadmap for the computation of persistent homology*](https://arxiv.org/abs/1506.08903) — incluye los diagramas de persistencia y las distancias entre ellos (inglés).

**Libro comercial opcional**

- [Edelsbrunner y Harer, *Computational Topology: An Introduction*](https://bookstore.ams.org/mbk-69) — el capítulo VIII trata la estabilidad de los diagramas (inglés).
