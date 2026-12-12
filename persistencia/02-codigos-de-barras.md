---
title: "02 · Filtraciones y códigos de barras"
layout: default
nav_order: 2
permalink: /persistencia/codigos-de-barras/
parent: "02 · Persistencia"
---
# 02 · Filtraciones y códigos de barras: el algoritmo de la homología persistente

**Duración sugerida:** 110–130 minutos.

**Requisitos previos:** clase 01 de este módulo; clase 03 del módulo 01.

**Herramientas:** papel y lápiz; Python recomendado.

## Qué aprenderás

- Ordenar los símplices de un complejo de Vietoris–Rips en una **filtración**.
- Explicar qué significa que un rasgo nazca y muera a cierta escala.
- Calcular la homología persistente con la reducción de la matriz de borde.
- Leer un **código de barras** y relacionar sus barras de dimensión 0 con los grupos de la clase 01 del módulo 01.

## 1. Intuición: una película en lugar de una foto

La clase anterior mostró que cada escala cuenta una historia distinta. En lugar de elegir una, imagina una película: ε empieza en 0 y crece poco a poco. Los símplices aparecen uno por uno y nunca desaparecen. Algunos rasgos, una pieza o un agujero, aparecen en una escala y se borran en otra. Anotar cuándo **nace** y cuándo **muere** cada rasgo es la homología persistente.

## 2. Filtración

Una **filtración** es una lista de complejos, cada uno contenido en el siguiente. Para Vietoris–Rips, cada símplice recibe un **valor**: la longitud de su arista más larga, que es la escala en la que aparece. Los vértices tienen valor 0. Al ordenar los símplices por valor, y a igual valor primero los de dimensión menor, cada símplice aparece después de todas sus caras.

## 3. Nacer y morir

Cuando se agrega un símplice σ de dimensión k, pasa una de dos cosas:

- Su borde ya era un borde en el complejo anterior, o era cero: σ **crea** un ciclo nuevo de dimensión k. Una arista que cierra un circuito crea un agujero; un vértice crea una pieza.
- Su borde era un ciclo que todavía no estaba relleno: σ **mata** a ese ciclo. Una arista que une dos piezas mata a una de ellas; un triángulo que tapa un agujero lo mata.

Cuando dos piezas se unen, muere la más joven. A esta regla se le llama **principio del anciano**, y hace que cada rasgo tenga un nacimiento y una muerte bien definidos. El resultado es una lista de **barras** [nace, muere). Un rasgo que nunca muere tiene una barra infinita.

## 4. Ejemplo a mano: el rectángulo

Toma los vértices de un rectángulo de 2 por 1. Los lados cortos miden 1, los largos 2 y las diagonales √5 ≈ 2.236.

- En ε = 0 nacen cuatro piezas.
- En ε = 1 aparecen los dos lados cortos y mueren dos piezas. Quedan dos.
- En ε = 2 aparece el primer lado largo y une las dos piezas restantes: muere una. El segundo lado largo cierra el circuito y nace un agujero.
- En ε = 2.236 aparecen las diagonales y todos los triángulos, y el agujero muere.

El código de barras es:

| Dimensión | Barras |
|---|---|
| 0 | [0, 1), [0, 1), [0, 2), [0, ∞) |
| 1 | [2, 2.236) |

Las muertes de dimensión 0 son las escalas de fusión que calculamos con `fusiones` en la clase 01 del módulo 01: la homología persistente de dimensión 0 es exactamente el agrupamiento jerárquico de enlace simple.

## 5. El algoritmo de reducción

Para calcular las barras de cualquier dimensión se arma una matriz de borde de toda la filtración: una columna por símplice, en el orden de la filtración, con unos en las filas de sus caras. Para cada columna j, llamamos **más bajo** de j a la fila del último uno de la columna.

El algoritmo recorre las columnas de izquierda a derecha. Mientras el más bajo de la columna j coincida con el más bajo de alguna columna anterior, le suma esa columna, módulo 2. Al terminar:

- Si la columna j quedó en cero, el símplice j crea un rasgo.
- Si no, y su más bajo es i, el símplice j mata al rasgo que creó el símplice i. La barra es [valor de i, valor de j).
- Los símplices que crean un rasgo y nunca son el más bajo de nadie dan barras infinitas.

Es la misma eliminación gaussiana de la clase 03 del módulo 01, con una sola restricción: solo se suma una columna a otra que está a su derecha, para respetar el orden en que aparecen los símplices. Esa restricción es lo que convierte un número de Betti en una historia de nacimientos y muertes.

Las barras de longitud cero, que nacen y mueren en la misma escala, no aportan nada y se descartan.

## 6. Ejemplo en Python sin dependencias

```python
import math
from itertools import combinations

def distancia(p, q):
    return math.sqrt(sum((a - b) ** 2 for a, b in zip(p, q)))

def filtracion_rips(puntos, eps_max, dim_max=2):
    """Lista de (valor, símplice) ordenada: valor = la arista más larga del símplice."""
    n = len(puntos)
    d = [[distancia(puntos[i], puntos[j]) for j in range(n)] for i in range(n)]
    lista = [(0.0, (i,)) for i in range(n)]
    for k in range(2, dim_max + 2):              # símplices con k vértices
        for s in combinations(range(n), k):
            valor = max(d[i][j] for i, j in combinations(s, 2))
            if valor <= eps_max:
                lista.append((valor, s))
    lista.sort(key=lambda par: (par[0], len(par[1]), par[1]))
    return lista

def persistencia(filtracion):
    """Reducción de la matriz de borde módulo 2. Devuelve barras (dimensión, nace, muere)."""
    indice = {s: i for i, (_, s) in enumerate(filtracion)}
    columnas = []
    for _, s in filtracion:
        col = 0
        if len(s) > 1:
            for cara in combinations(s, len(s) - 1):
                col |= 1 << indice[cara]
        columnas.append(col)

    dueno = {}                     # fila más baja -> columna que la tiene
    barras = []
    pareado = set()
    for j in range(len(columnas)):
        col = columnas[j]
        while col and (col.bit_length() - 1) in dueno:
            col ^= columnas[dueno[col.bit_length() - 1]]
        columnas[j] = col
        if col:
            i = col.bit_length() - 1   # el símplice i nació un ciclo que j rellena
            dueno[i] = j
            pareado.update((i, j))
            nace, muere = filtracion[i][0], filtracion[j][0]
            if muere > nace:
                barras.append((len(filtracion[i][1]) - 1, nace, muere))
    dim_top = max(len(s) for _, s in filtracion) - 1
    for i, (valor, s) in enumerate(filtracion):
        if i not in pareado and len(s) - 1 < dim_top:   # la dimensión de arriba no tiene quién la rellene
            barras.append((len(s) - 1, valor, math.inf))
    return sorted(barras)

rectangulo = [(0, 0), (2, 0), (2, 1), (0, 1)]
for dim, nace, muere in persistencia(filtracion_rips(rectangulo, 3.0)):
    print(dim, round(nace, 3), round(muere, 3))
# 0 0.0 1.0
# 0 0.0 1.0
# 0 0.0 2.0
# 0 0.0 inf
# 1 2.0 2.236

hexagono = [(math.cos(k * math.pi / 3), math.sin(k * math.pi / 3)) for k in range(6)]
for dim, nace, muere in persistencia(filtracion_rips(hexagono, 2.5, dim_max=3)):
    if dim > 0:
        print(dim, round(nace, 3), round(muere, 3))
# 1 1.0 1.732
# 2 1.732 2.0
```

El hexágono, con símplices hasta dimensión 3, cuenta en un solo cálculo la historia de la clase anterior: un agujero que vive entre 1 y 1.732 y una cavidad que vive entre 1.732 y 2.

## 7. Ejercicios

1. Calcula a mano el código de barras de tres puntos en línea recta, en 0, 1 y 3.
2. Para el cuadrado de lado 1, ¿qué barras de dimensión 1 esperas? Comprueba con el código.
3. ¿Por qué en el rectángulo nace el agujero en 2 y no en 1?
4. Agrega un quinto punto en el centro del rectángulo, en (1, 0.5). ¿Qué crees que pasa con la barra de dimensión 1? Compruébalo con el código.
5. Explica por qué la reducción solo puede sumar columnas de la izquierda a columnas de la derecha.
6. Si una nube tiene n puntos, ¿cuántas barras de dimensión 0 tiene su código de barras, contando la infinita?

## 8. Respuestas razonadas

1. Nacen tres piezas en 0. En ε = 1 se unen 0 y 1: muere una. En ε = 2 se unen 1 y 3: muere otra. Las barras son [0, 1), [0, 2) y [0, ∞), sin barras de dimensión 1, porque el triángulo de los tres puntos aparece en el mismo momento que la arista más larga.
2. La barra [1, 1.414): el agujero nace al cerrarse el cuarto lado y muere al llegar las diagonales con sus triángulos.
3. Con ε = 1 solo están los dos lados cortos, que no forman un circuito. El circuito se cierra con el segundo lado largo, en ε = 2.
4. El centro está a 1.118 de cada esquina. En ε = 1.118 se une a las cuatro esquinas a la vez, y los triángulos con dos esquinas a distancia 1 aparecen también. Cuando en ε = 2 se cierra el circuito exterior, los triángulos que pasan por el centro ya lo rellenan, así que la barra de dimensión 1 desaparece: un solo punto en el lugar adecuado borró el agujero. Por eso los datos ruidosos dentro de un agujero son un problema, que la clase 03 trata.
5. Porque la columna de un símplice representa lo que pasa cuando ese símplice aparece. Sumarle la columna de un símplice que todavía no existe usaría información del futuro de la filtración y cambiaría el momento en que se cierra o se rellena cada ciclo.
6. n barras: una por punto, porque cada punto nace como una pieza. Todas mueren menos una, que es la barra infinita de la única pieza que queda al final.

## 9. Conexión con la investigación

El algoritmo de reducción fue propuesto por Edelsbrunner, Letscher y Zomorodian en 2002 y escrito en la forma actual de matrices por Zomorodian y Carlsson en 2005. Todos los programas modernos, como Ripser, GUDHI y PHAT, implementan esta reducción con trucos para hacerla mucho más rápida, como recorrer las columnas en otro orden o no construir la matriz entera. En neurociencia, los códigos de barras se usan para resumir la forma de la actividad de una población de neuronas: si la actividad forma un anillo, debe aparecer una barra de dimensión 1 mucho más larga que las demás, como veremos en la próxima clase.

## Recursos para profundizar

**Gratuitos**

- [Otter, Porter, Tillmann, Grindrod y Harrington, *A roadmap for the computation of persistent homology*](https://arxiv.org/abs/1506.08903) — explica el algoritmo de reducción con un ejemplo paso a paso y compara los programas que lo implementan (inglés).
- [Ghrist, *Barcodes: the persistent topology of data*](https://www.ams.org/journals/bull/2008-45-01/S0273-0979-07-01191-3/) — artículo introductorio y muy legible sobre los códigos de barras (inglés).

**Libro comercial opcional**

- [Edelsbrunner y Harer, *Computational Topology: An Introduction*](https://bookstore.ams.org/mbk-69) — el capítulo VII trata la persistencia y su algoritmo (inglés).
