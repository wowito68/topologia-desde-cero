---
title: "01 · El complejo de Vietoris–Rips"
layout: default
nav_order: 1
permalink: /persistencia/vietoris-rips/
parent: "02 · Persistencia"
---
# 01 · El complejo de Vietoris–Rips: de puntos a formas

**Duración sugerida:** 90–110 minutos.

**Requisitos previos:** módulo 01 completo.

**Herramientas:** papel, regla y compás; Python recomendado.

## Qué aprenderás

- Construir el complejo de Vietoris–Rips de una nube de puntos a una escala dada.
- Explicar por qué basta conocer las distancias entre pares de puntos.
- Calcular sus números de Betti con el código del módulo 01.
- Ver con un ejemplo que la forma depende de la escala, y que algunas escalas muestran agujeros o cavidades que la nube no tiene.
- Estimar cuántos símplices produce el complejo y por qué crece tan rápido.

## 1. Intuición: engordar los puntos

En la clase 01 del módulo 01 unimos dos puntos si estaban a distancia menor o igual que ε, y así contamos piezas. Para ver agujeros hace falta más: hay que decidir cuándo rellenar un triángulo. La idea más simple es esta: si tres puntos están cerca **de dos en dos**, rellena el triángulo; si cuatro lo están, rellena el tetraedro, y así sucesivamente.

## 2. Definición

El **complejo de Vietoris–Rips** a escala ε, que escribimos VR(ε), tiene un símplice por cada grupo de puntos cuyas distancias, de dos en dos, son todas menores o iguales que ε.

Dos consecuencias importantes:

- Para construirlo solo hace falta la **matriz de distancias**. Los puntos pueden ser neuronas, palabras o imágenes, siempre que sepas medir qué tan lejos está cada par.
- Las aristas deciden todo: un grupo de puntos forma un símplice justo cuando todas sus aristas están. En el lenguaje de grafos, los símplices son los **cliques** del grafo de las aristas.

## 3. Ejemplo a mano: el cuadrado

Toma los cuatro vértices de un cuadrado de lado 1. Sus distancias son 1 para los lados y √2 ≈ 1.414 para las diagonales.

| Escala | Qué hay | Betti |
|---|---|---|
| ε < 1 | cuatro puntos sueltos | [4] |
| 1 ≤ ε < 1.414 | el borde del cuadrado | [1, 1] |
| ε ≥ 1.414 | todo: 6 aristas, 4 triángulos y el tetraedro | [1, 0, 0] |

Entre 1 y 1.414, el complejo tiene un agujero: los cuatro lados forman un ciclo y no hay triángulos que lo rellenen. En cuanto aparecen las diagonales, aparecen también los cuatro triángulos y el tetraedro, y el agujero se tapa.

Una advertencia práctica: para calcular b_k correctamente hacen falta los símplices hasta la dimensión k + 1. Si en el cuadrado con ε = 1.5 te quedas en los triángulos, el código ve los cuatro triángulos sin el tetraedro que los rellena y concluye que hay una cavidad, como en una esfera hueca.

## 4. Ejemplo sorprendente: el hexágono

Toma seis puntos en los vértices de un hexágono regular de lado 1. Cada punto está a distancia 1 de sus dos vecinos, a √3 ≈ 1.732 de los dos siguientes y a 2 del opuesto.

- Con 1 ≤ ε < 1.732 se ve un círculo: b = [1, 1].
- Con 1.732 ≤ ε < 2, cada punto está unido a todos menos a su opuesto. Esa es justo la forma del **octaedro**: seis vértices, doce aristas y ocho triángulos, sin tetraedros, porque cualquier grupo de cuatro puntos incluye una pareja de opuestos. El resultado es una esfera hueca: b = [1, 0, 1].
- Con ε ≥ 2 todo está unido y no queda nada: b = [1, 0, 0].

Una nube de seis puntos en un plano produjo, a cierta escala, una cavidad de dimensión 2. La lección es que una sola escala puede engañar, y es la razón de la próxima clase: en lugar de elegir una escala, se miran todas y se pregunta qué rasgos duran.

## 5. Cuántos símplices

Si todos los puntos están unidos, el complejo tiene todos los subconjuntos posibles. Con 20 puntos y hasta tetraedros hay 20 vértices, 190 aristas, 1140 triángulos y 4845 tetraedros. Con 1000 puntos, los triángulos ya son más de 166 millones. Por eso en la práctica se limita la escala máxima y la dimensión, y por eso existen programas como Ripser, que veremos en el módulo 05, diseñados para no guardar todos los símplices a la vez.

## 6. Ejemplo en Python sin dependencias

El código construye VR(ε) agregando vértices uno a uno: un símplice crece con un vértice nuevo si ese vértice es vecino de todos los que ya tiene. Las funciones `cerrar`, `rango_z2` y `betti` son las de la clase 03 del módulo 01.

```python
import math
from itertools import combinations

# cerrar, rango_z2 y betti son las funciones de la clase 03 del módulo 01.
def cerrar(simplices):
    complejo = set()
    for s in simplices:
        s = tuple(sorted(s))
        for k in range(1, len(s) + 1):
            complejo.update(combinations(s, k))
    return complejo

def rango_z2(filas):
    pivotes = {}
    for fila in filas:
        while fila:
            alto = fila.bit_length() - 1
            if alto not in pivotes:
                pivotes[alto] = fila
                break
            fila ^= pivotes[alto]
    return len(pivotes)

def betti(simplices):
    complejo = cerrar(simplices)
    por_dim = {}
    for s in complejo:
        por_dim.setdefault(len(s) - 1, []).append(s)
    dmax = max(por_dim)
    indice = {d: {s: i for i, s in enumerate(sorted(por_dim[d]))} for d in por_dim}
    rango = {0: 0, dmax + 1: 0}
    for d in range(1, dmax + 1):
        filas = []
        for s in por_dim[d]:
            fila = 0
            for cara in combinations(s, d):
                fila |= 1 << indice[d - 1][cara]
            filas.append(fila)
        rango[d] = rango_z2(filas)
    return [len(por_dim[d]) - rango[d] - rango[d + 1] for d in range(dmax + 1)]

def distancia(p, q):
    return math.sqrt(sum((a - b) ** 2 for a, b in zip(p, q)))

def vietoris_rips(puntos, eps, dim_max=2):
    """Todos los símplices de dimensión <= dim_max cuyos vértices están a distancia <= eps de dos en dos."""
    n = len(puntos)
    vecinos = {i: set() for i in range(n)}
    for i, j in combinations(range(n), 2):
        if distancia(puntos[i], puntos[j]) <= eps:
            vecinos[i].add(j)
            vecinos[j].add(i)
    simplices = [(i,) for i in range(n)]
    actuales = simplices
    for _ in range(dim_max):
        nuevos = []
        for s in actuales:          # se agrega un vértice mayor que sea vecino de todos
            for v in vecinos[s[-1]]:
                if v > s[-1] and all(v in vecinos[u] for u in s):
                    nuevos.append(s + (v,))
        simplices += nuevos
        actuales = nuevos
    return simplices

def conteo(simplices):
    c = {}
    for s in simplices:
        c[len(s) - 1] = c.get(len(s) - 1, 0) + 1
    return [c[d] for d in sorted(c)]

cuadrado = [(0, 0), (1, 0), (1, 1), (0, 1)]
hexagono = [(math.cos(k * math.pi / 3), math.sin(k * math.pi / 3)) for k in range(6)]

for nombre, puntos, escalas in [("cuadrado", cuadrado, [0.5, 1.0, 1.5]),
                                ("hexágono", hexagono, [0.5, 1.01, 1.75, 2.01])]:
    for eps in escalas:
        vr = vietoris_rips(puntos, eps, dim_max=3)
        print(nombre, eps, conteo(vr), betti(vr)[:3])
# cuadrado 0.5 [4] [4]
# cuadrado 1.0 [4, 4] [1, 1]
# cuadrado 1.5 [4, 6, 4, 1] [1, 0, 0]
# hexágono 0.5 [6] [6]
# hexágono 1.01 [6, 6] [1, 1]
# hexágono 1.75 [6, 12, 8] [1, 0, 1]
# hexágono 2.01 [6, 15, 20, 15] [1, 0, 0]

# Si se corta en triángulos, el cuadrado lleno parece una esfera hueca:
print(betti(vietoris_rips(cuadrado, 1.5, dim_max=2)))
# [1, 0, 1]
```

## 7. Ejercicios

1. Tres puntos forman un triángulo equilátero de lado 2. ¿Cuál es VR(ε) para ε = 1, 2 y 3? ¿Cuándo aparece un agujero?
2. Cinco puntos en los vértices de un pentágono regular de lado 1 tienen diagonales de longitud 1.618. ¿Qué números de Betti tiene VR(ε) para ε = 1.2 y para ε = 1.7?
3. Si una nube tiene 100 puntos y todos están unidos, ¿cuántos triángulos tiene el complejo?
4. Con el código, calcula VR(ε) del hexágono con ε = 1.75 pero con `dim_max=2`. ¿Cambia el resultado? ¿Por qué?
5. Toma ocho puntos en los vértices de un octágono regular de radio 1 y prueba las escalas 0.8, 1.5 y 1.9. Describe lo que ves.
6. ¿Por qué el complejo de Vietoris–Rips solo necesita la matriz de distancias? Da un ejemplo de datos sin coordenadas en los que se podría usar.

## 8. Respuestas razonadas

1. Con ε = 1, tres puntos sueltos. Con ε = 2 están las tres aristas y también el triángulo, porque las tres distancias son menores o iguales que 2. Con ε = 3 es lo mismo. Nunca aparece un agujero: en Vietoris–Rips, un triángulo se rellena en cuanto están sus tres aristas.
2. Con ε = 1.2, solo los lados: un círculo, [1, 1]. Con ε = 1.7 están todas las aristas y todos los triángulos posibles, así que es un símplice lleno: [1, 0, 0].
3. C(100, 3) = 161 700 triángulos.
4. No cambia, porque el octaedro no tiene tetraedros que cortar: con 1.75 no hay grupos de cuatro puntos unidos de dos en dos.
5. El lado mide 0.765, la siguiente distancia 1.414 y la siguiente 1.848. Con 0.8 se ve un círculo, [1, 1]. Con 1.5 cada punto se une a los dos siguientes y el resultado sigue teniendo un agujero, [1, 1]. Con 1.9 cada punto se une a todos menos a su opuesto, como en el hexágono, pero ahora hay 16 tetraedros y ningún símplice de dimensión 4. Con `dim_max=5`, el código da [1, 0, 0, 1]: una esfera de tres dimensiones, una cavidad un nivel más arriba que la del hexágono.
6. Porque un símplice se decide con las distancias de dos en dos. Sirve, por ejemplo, para neuronas, si la "distancia" entre dos neuronas es qué tan distinta es su actividad, o para documentos, con una medida de qué tan distintos son sus textos.

## 9. Conexión con la investigación

El complejo de Vietoris–Rips es la construcción más usada en el análisis topológico de datos porque solo pide una matriz de distancias. Esa ventaja es central en neurociencia: Giusti, Pastalkova, Curto e Itskov usaron en 2015 la matriz de correlaciones entre neuronas del hipocampo, sin ninguna coordenada, y construyeron con ella complejos de cliques, que son la misma idea que Vietoris–Rips, para detectar estructura geométrica en la actividad. El ejemplo del hexágono no es una rareza: Adamaszek y Adams calcularon en 2017 la forma exacta de los complejos de Vietoris–Rips de puntos sobre un círculo y mostraron que, según la escala, aparecen esferas de dimensiones cada vez mayores.

## Recursos para profundizar

**Gratuitos**

- [Ghrist, *Elementary Applied Topology* (capítulos en PDF)](https://www2.math.upenn.edu/~ghrist/notes.html) — presenta los complejos de Vietoris–Rips y de Čech con ejemplos aplicados (inglés).
- [Otter, Porter, Tillmann, Grindrod y Harrington, *A roadmap for the computation of persistent homology*](https://arxiv.org/abs/1506.08903) — guía práctica que explica cómo se construyen estos complejos y cómo los calculan los programas actuales (inglés).

**Libro comercial opcional**

- [Edelsbrunner y Harer, *Computational Topology: An Introduction*](https://bookstore.ams.org/mbk-69) — el capítulo III trata los complejos que se construyen a partir de puntos (inglés).
