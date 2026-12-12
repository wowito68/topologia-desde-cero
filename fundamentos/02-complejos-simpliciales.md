---
title: "02 · Complejos simpliciales"
layout: default
nav_order: 2
permalink: /fundamentos/complejos-simpliciales/
parent: "01 · Fundamentos"
---
# 02 · Complejos simpliciales y la característica de Euler

**Duración sugerida:** 80–100 minutos.

**Requisitos previos:** clase 01; combinaciones (cuántas formas hay de elegir k elementos de n).

**Herramientas:** papel y lápices de colores; Python opcional.

## Qué aprenderás

- Reconocer los símplices de dimensión 0, 1, 2 y 3 y sus caras.
- Decidir si una lista de símplices forma un complejo simplicial.
- Describir una superficie, como una esfera o un toro, con una lista finita de triángulos.
- Calcular la característica de Euler y explicar por qué no depende de cómo triangules una forma.
- Ver un caso en el que la característica de Euler no basta para distinguir dos formas.

## 1. Intuición: armar formas con triángulos

En la clase 01 unimos puntos con aristas y obtuvimos un grafo. Un grafo ve piezas, pero no agujeros: el hexágono de la clase pasada y un hexágono relleno tienen las mismas aristas. Para distinguirlos hay que poder decir "este espacio está lleno". La forma más simple de rellenar es con triángulos, y si queremos rellenar volúmenes, con tetraedros.

Una forma armada así, pegando piezas simples por sus bordes, se llama **complejo simplicial**. Es la estructura de datos básica de la topología computacional: una computadora no entiende "una esfera", pero sí entiende una lista de triángulos.

## 2. Símplices y caras

Un **símplice** de dimensión k es la figura más simple con k + 1 vértices:

| Dimensión | Nombre | Vértices | Ejemplo |
|---|---|---|---|
| 0 | vértice | 1 | [a] |
| 1 | arista | 2 | [a, b] |
| 2 | triángulo | 3 | [a, b, c] |
| 3 | tetraedro | 4 | [a, b, c, d] |

Las **caras** de un símplice son los símplices que se forman con parte de sus vértices. El triángulo [a, b, c] tiene tres aristas, [a, b], [a, c] y [b, c], y tres vértices. En general, un símplice de dimensión k tiene

$$
\binom{k+1}{j+1}
$$

caras de dimensión j. Por ejemplo, un tetraedro tiene 4 caras triangulares, 6 aristas y 4 vértices.

## 3. Complejos simpliciales

Un **complejo simplicial** es una colección de símplices que cumple dos reglas:

1. Si un símplice está en la colección, todas sus caras también están.
2. Dos símplices solo se tocan a lo largo de una cara que comparten.

En la computadora basta con la primera regla: guardamos cada símplice como el conjunto de sus vértices, y la segunda regla se cumple sola. Así, para dar un complejo solo hace falta listar sus símplices más grandes y "cerrar" la lista agregando todas las caras.

Con esto se pueden describir formas conocidas con pocos datos:

- **Borde del triángulo:** las aristas [0, 1], [1, 2] y [0, 2]. Es un círculo.
- **Triángulo lleno:** el triángulo [0, 1, 2] con sus caras. Es un disco.
- **Superficie del tetraedro:** sus cuatro triángulos, sin el interior. Es una esfera.
- **Toro de 7 vértices:** los 14 triángulos [i, i+1, i+3] y [i, i+2, i+3], con los números módulo 7. Es la superficie de una dona, armada con el menor número posible de vértices.

## 4. La característica de Euler

Si n_k es el número de símplices de dimensión k, la **característica de Euler** es la suma alternada

$$
\chi = n_0 - n_1 + n_2 - n_3 + \cdots = \sum_{k} (-1)^k \, n_k
$$

Para un poliedro, es la fórmula de Euler V − A + C: vértices menos aristas más caras.

Ejemplo a mano con el triángulo lleno: 3 vértices, 3 aristas y 1 triángulo dan χ = 3 − 3 + 1 = 1. Ahora pon un vértice nuevo d en el centro y une d con cada esquina. Quedan 4 vértices, 6 aristas y 3 triángulos: χ = 4 − 6 + 3 = 1. Cambiaste la triangulación, pero no la forma, y χ no cambió.

Eso no es casualidad. La característica de Euler es un **invariante topológico**: dos complejos que representan la misma forma, aunque tengan triángulos distintos, tienen la misma χ. Por eso sirve para distinguir formas:

| Forma | n_0, n_1, n_2 | χ |
|---|---|---|
| Disco (triángulo lleno) | 3, 3, 1 | 1 |
| Círculo (borde del triángulo) | 3, 3, 0 | 0 |
| Esfera (superficie del tetraedro) | 4, 6, 4 | 2 |
| Toro de 7 vértices | 7, 21, 14 | 0 |

Una esfera nunca tiene la misma χ que un toro, sin importar cómo las triangules.

## 5. Lo que χ no ve

Un solo número no puede ver todo. Un círculo tiene χ = 0. Dos círculos separados tienen el doble de vértices y el doble de aristas, así que también χ = 6 − 6 = 0. Son formas distintas, una pieza contra dos, con la misma característica de Euler. Lo mismo pasa con el toro: χ = 0 igual que el círculo, aunque uno es una superficie y el otro una curva.

El problema es que χ mezcla en una suma las piezas, los agujeros y las cavidades, y unos pueden cancelar a otros. La clase 03 separa esa suma en sus partes: los números de Betti.

## 6. Ejemplo en Python sin dependencias

```python
from itertools import combinations

def cerrar(simplices):
    """Agrega todas las caras de cada símplice: el resultado es un complejo."""
    complejo = set()
    for s in simplices:
        s = tuple(sorted(s))
        for k in range(1, len(s) + 1):
            complejo.update(combinations(s, k))
    return complejo

def contar(complejo):
    """Cuántos símplices hay de cada dimensión (dimensión = vértices - 1)."""
    cuenta = {}
    for s in complejo:
        d = len(s) - 1
        cuenta[d] = cuenta.get(d, 0) + 1
    return [cuenta.get(d, 0) for d in range(max(cuenta) + 1)]

def euler(complejo):
    return sum((-1) ** d * n for d, n in enumerate(contar(complejo)))

toro = [t for i in range(7)
        for t in [(i, (i + 1) % 7, (i + 3) % 7), (i, (i + 2) % 7, (i + 3) % 7)]]

ejemplos = {
    "triángulo lleno": [(0, 1, 2)],
    "triángulo subdividido": [(0, 1, 3), (1, 2, 3), (0, 2, 3)],
    "borde del triángulo": [(0, 1), (1, 2), (0, 2)],
    "superficie del tetraedro": [(0, 1, 2), (0, 1, 3), (0, 2, 3), (1, 2, 3)],
    "toro de 7 vértices": toro,
}
for nombre, s in ejemplos.items():
    c = cerrar(s)
    print(f"{nombre:25s} {contar(c)}  χ = {euler(c)}")
# triángulo lleno           [3, 3, 1]  χ = 1
# triángulo subdividido     [4, 6, 3]  χ = 1
# borde del triángulo       [3, 3]  χ = 0
# superficie del tetraedro  [4, 6, 4]  χ = 2
# toro de 7 vértices        [7, 21, 14]  χ = 0
```

`cerrar` aplica la primera regla de los complejos. Guardar cada símplice como una tupla ordenada hace que [2, 0, 1] y [0, 1, 2] sean el mismo objeto, como debe ser. Una comprobación útil para el toro: cada una de sus 21 aristas está en exactamente dos triángulos, como en cualquier superficie sin borde.

## 7. Ejercicios

1. ¿Cuántas caras de cada dimensión tiene un símplice de dimensión 4 (cinco vértices)?
2. ¿La colección [0, 1, 2], [0, 1], [1, 2] es un complejo simplicial? Si no, ¿qué falta?
3. Un cuadrado lleno se puede partir en dos triángulos, [0, 1, 2] y [0, 2, 3]. Cuenta vértices, aristas y triángulos y calcula χ. ¿Coincide con el triángulo lleno?
4. El octaedro tiene 6 vértices, 12 aristas y 8 triángulos. ¿Qué forma tiene su superficie según χ?
5. Calcula χ del tetraedro sólido, es decir, la superficie más el tetraedro [0, 1, 2, 3] del interior.
6. Dos triángulos que se tocan solo en un vértice, [0, 1, 2] y [0, 3, 4], forman un "moño". Calcula χ y compáralo con dos triángulos separados.
7. Usa el código para calcular χ de la figura ocho: dos círculos que comparten el vértice 0, con aristas [0, 1], [1, 2], [0, 2], [0, 3], [3, 4] y [0, 4].

## 8. Respuestas razonadas

1. Con 5 vértices: 5 vértices, C(5, 2) = 10 aristas, C(5, 3) = 10 triángulos, C(5, 4) = 5 tetraedros y el propio símplice. Comprobación: 5 − 10 + 10 − 5 + 1 = 1, como todo símplice lleno.
2. No: falta la arista [0, 2] y los vértices [0], [1] y [2]. Con `cerrar` se agregan solos.
3. 4 vértices, 5 aristas (los cuatro lados y la diagonal) y 2 triángulos: χ = 4 − 5 + 2 = 1. Coincide con el triángulo lleno porque los dos son discos.
4. χ = 6 − 12 + 8 = 2: es una esfera, como la superficie del tetraedro. Con la característica de Euler no se distinguen, y está bien, porque topológicamente son la misma forma.
5. 4 − 6 + 4 − 1 = 1. Rellenar el interior lo convierte en una bola sólida, que se comporta como un punto: χ = 1, igual que un disco.
6. 5 vértices, 6 aristas y 2 triángulos dan χ = 1. Dos triángulos separados tienen 6, 6 y 2, así que χ = 2. Compartir un vértice unió dos piezas en una, y χ bajó en uno.
7. `contar` da [5, 6] y χ = −1. Dos círculos separados tienen χ = 0 + 0 = 0; pegarlos en un vértice convierte dos vértices en uno, así que χ baja en uno y queda −1.

## 9. Conexión con la investigación

Los complejos simpliciales son la forma estándar de guardar mallas en gráficos por computadora y en simulaciones de elemento finito, y son el punto de partida de toda biblioteca de análisis topológico de datos. En neurociencia aparecen de manera natural: si un grupo de neuronas se activa siempre junto, se puede tratar a ese grupo como un símplice. Con esa idea, Curto e Itskov (2008) mostraron que los patrones de coactivación de las células de lugar del hipocampo bastan para reconstruir la forma del ambiente que recorre el animal. La próxima clase convierte un complejo en matrices de ceros y unos para contar sus piezas y agujeros uno por uno.

## Recursos para profundizar

**Gratuitos**

- [Ghrist, *Elementary Applied Topology* (capítulos en PDF)](https://www2.math.upenn.edu/~ghrist/notes.html) — trata los complejos simpliciales y la característica de Euler con muchos ejemplos aplicados (inglés).
- [Hatcher, *Algebraic Topology*](https://pi.math.cornell.edu/~hatcher/AT/ATpage.html) — la sección 2.1 construye la homología simplicial con todo rigor (inglés).

**Libro comercial opcional**

- [Edelsbrunner y Harer, *Computational Topology: An Introduction*](https://bookstore.ams.org/mbk-69) — los capítulos II y III tratan superficies y complejos desde los algoritmos (inglés).
