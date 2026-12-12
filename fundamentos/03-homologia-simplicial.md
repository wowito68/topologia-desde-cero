---
title: "03 · Homología simplicial"
layout: default
nav_order: 3
permalink: /fundamentos/homologia-simplicial/
parent: "01 · Fundamentos"
---
# 03 · Homología simplicial: números de Betti con aritmética módulo 2

**Duración sugerida:** 110–130 minutos.

**Requisitos previos:** clases 01 y 02; rango de una matriz y eliminación gaussiana.

**Herramientas:** papel y calculadora; Python recomendado.

## Qué aprenderás

- Sumar símplices con aritmética módulo 2 y escribir cadenas.
- Calcular el borde de una cadena y comprobar que el borde de un borde es cero.
- Distinguir ciclos de bordes y explicar por qué un agujero es un ciclo que no es borde.
- Calcular los números de Betti de un complejo con rangos de matrices de ceros y unos.
- Relacionar los números de Betti con la característica de Euler.

## 1. Intuición: contar piezas, agujeros y cavidades por separado

La clase 02 terminó con un problema: un círculo y dos círculos tienen la misma χ. Queremos tres números en lugar de uno:

- b_0: cuántas **piezas** tiene la forma.
- b_1: cuántos **agujeros** tiene, como el de un anillo.
- b_2: cuántas **cavidades** encierra, como el interior hueco de una pelota.

Se llaman **números de Betti**. Un círculo tiene b_0 = 1 y b_1 = 1; dos círculos tienen b_0 = 2 y b_1 = 2. Ahora sí se distinguen.

¿Cómo detecta una computadora un agujero? Con esta idea: un agujero es un **camino cerrado que no rodea nada lleno**. El borde de un triángulo hueco es un camino cerrado que no se puede "rellenar" con triángulos del complejo. El borde de un triángulo lleno también es un camino cerrado, pero sí se rellena: es el borde del triángulo. La homología convierte esta idea en álgebra lineal.

## 2. Cadenas módulo 2

Una **cadena** de dimensión k es una suma de símplices de dimensión k, por ejemplo [a, b] + [b, c]. Trabajamos con coeficientes en Z_2, los números 0 y 1 con la regla 1 + 1 = 0. Eso significa que sumar un símplice dos veces lo borra:

$$
([a,b] + [b,c]) + ([b,c] + [c,a]) = [a,b] + [c,a]
$$

Con Z_2 no hay que preocuparse por la orientación de los símplices ni por los signos. Una cadena es simplemente un **subconjunto** de símplices, y sumar dos cadenas es quedarse con los símplices que aparecen en una sola de ellas. Las cadenas de dimensión k forman un espacio vectorial de dimensión n_k: cada símplice es un vector de la base.

## 3. El operador borde

El **borde** de un símplice es la suma de sus caras de una dimensión menos:

$$
\partial\,[v_0, v_1, \dots, v_k] = \sum_{i=0}^{k} [v_0, \dots, \widehat{v_i}, \dots, v_k]
$$

donde el gorro indica que ese vértice se quita. Por ejemplo, ∂[a, b] = [a] + [b] y ∂[a, b, c] = [b, c] + [a, c] + [a, b]. El borde de una cadena es la suma de los bordes de sus símplices.

La propiedad clave es que **el borde de un borde es cero**:

$$
\partial\,\partial\,[a,b,c] = \partial[b,c] + \partial[a,c] + \partial[a,b] = ([b]+[c]) + ([a]+[c]) + ([a]+[b]) = 0
$$

porque cada vértice aparece dos veces. Esto vale para cualquier símplice: cada cara de dos niveles abajo se obtiene quitando dos vértices, en un orden o en el otro, así que aparece exactamente dos veces y se cancela.

## 4. Ciclos, bordes y números de Betti

- Un **ciclo** es una cadena con borde cero. En dimensión 1, son los caminos cerrados: cada vértice se toca un número par de veces.
- Un **borde** es una cadena que es el borde de algo de una dimensión mayor.

Como ∂∂ = 0, todo borde es un ciclo. Los agujeros son los ciclos que **no** son bordes. El número de Betti cuenta cuántos ciclos independientes hay que no se explican como bordes:

$$
b_k = \dim(\text{ciclos}_k) - \dim(\text{bordes}_k)
$$

Si escribimos $$\partial_k$$ como una matriz, con una fila por símplice de dimensión k y una columna por cara de dimensión k − 1, los ciclos son el núcleo de $$\partial_k$$ y los bordes son la imagen de $$\partial_{k+1}$$. Con el teorema del rango queda una fórmula que solo usa rangos:

$$
b_k = (n_k - \operatorname{rango}\partial_k) - \operatorname{rango}\partial_{k+1}
$$

con ∂_0 = 0, porque los vértices no tienen borde.

## 5. Ejemplo a mano: el triángulo hueco y el lleno

Toma el borde del triángulo, con vértices a, b, c y aristas [a, b], [b, c], [a, c]. La matriz de ∂_1 tiene una fila por arista y una columna por vértice:

$$
\partial_1 =
\begin{bmatrix}
1 & 1 & 0 \\
0 & 1 & 1 \\
1 & 0 & 1
\end{bmatrix}
\qquad
\begin{matrix} [a,b] \\ [b,c] \\ [a,c] \end{matrix}
$$

La suma de las tres filas es cero módulo 2, y dos filas cualesquiera son independientes, así que el rango es 2. No hay triángulos, así que ∂_2 = 0. Entonces:

- b_0 = (3 − 0) − 2 = 1: una pieza.
- b_1 = (3 − 2) − 0 = 1: un agujero. El ciclo es [a, b] + [b, c] + [a, c], y nada lo rellena.

Ahora agrega el triángulo [a, b, c]. Su borde es la suma de las tres aristas, así que ∂_2 es una fila de tres unos y tiene rango 1:

- b_0 sigue siendo 1.
- b_1 = (3 − 2) − 1 = 0: el único ciclo ahora es un borde, y el agujero desapareció.
- b_2 = (1 − 1) − 0 = 0: no hay cavidades.

## 6. Betti y Euler

Los números de Betti refinan la característica de Euler. Siempre se cumple la **fórmula de Euler–Poincaré**:

$$
\chi = \sum_k (-1)^k\, n_k = \sum_k (-1)^k\, b_k
$$

Por eso χ no distinguía el círculo de dos círculos: 1 − 1 = 0 y 2 − 2 = 0. Las piezas y los agujeros se cancelaban en la suma. Los números de Betti los muestran por separado.

| Forma | Betti | χ |
|---|---|---|
| Disco | 1, 0, 0 | 1 |
| Círculo | 1, 1 | 0 |
| Dos círculos | 2, 2 | 0 |
| Esfera | 1, 0, 1 | 2 |
| Toro | 1, 2, 1 | 0 |

El toro tiene dos agujeros independientes: el que rodea el hueco central de la dona y el que da la vuelta al tubo. Y encierra una cavidad, el interior del tubo.

## 7. Ejemplo en Python sin dependencias

Para calcular rangos módulo 2 guardamos cada fila como un número entero en binario: el bit j vale 1 si la fila tiene un 1 en la columna j. Sumar dos filas en Z_2 es el XOR de los enteros, `^` en Python, y la eliminación gaussiana se vuelve muy corta.

```python
from itertools import combinations

def cerrar(simplices):
    complejo = set()
    for s in simplices:
        s = tuple(sorted(s))
        for k in range(1, len(s) + 1):
            complejo.update(combinations(s, k))
    return complejo

def rango_z2(filas):
    """Rango de una matriz de ceros y unos con aritmética módulo 2.
    Cada fila es un entero: su bit j vale 1 si la columna j tiene un 1."""
    pivotes = {}                    # bit más alto -> fila que lo tiene
    for fila in filas:
        while fila:
            alto = fila.bit_length() - 1
            if alto not in pivotes:
                pivotes[alto] = fila
                break
            fila ^= pivotes[alto]   # sumar dos filas en Z2 es un XOR
    return len(pivotes)

def betti(simplices):
    complejo = cerrar(simplices)
    por_dim = {}
    for s in complejo:
        por_dim.setdefault(len(s) - 1, []).append(s)
    dmax = max(por_dim)
    indice = {d: {s: i for i, s in enumerate(sorted(por_dim[d]))} for d in por_dim}
    rango = {0: 0, dmax + 1: 0}     # ∂0 y ∂(dmax+1) son cero
    for d in range(1, dmax + 1):
        filas = []
        for s in por_dim[d]:        # el borde de s es la suma de sus caras
            fila = 0
            for cara in combinations(s, d):
                fila |= 1 << indice[d - 1][cara]
            filas.append(fila)
        rango[d] = rango_z2(filas)
    # b_k = dim(ciclos) - dim(bordes) = (n_k - rango_k) - rango_(k+1)
    return [len(por_dim[d]) - rango[d] - rango[d + 1] for d in range(dmax + 1)]

toro = [t for i in range(7)
        for t in [(i, (i + 1) % 7, (i + 3) % 7), (i, (i + 2) % 7, (i + 3) % 7)]]

ejemplos = {
    "triángulo lleno": [(0, 1, 2)],
    "borde del triángulo": [(0, 1), (1, 2), (0, 2)],
    "dos círculos": [(0, 1), (1, 2), (0, 2), (3, 4), (4, 5), (3, 5)],
    "superficie del tetraedro": [(0, 1, 2), (0, 1, 3), (0, 2, 3), (1, 2, 3)],
    "toro de 7 vértices": toro,
}
for nombre, s in ejemplos.items():
    b = betti(s)
    chi = sum((-1) ** k * x for k, x in enumerate(b))
    print(f"{nombre:25s} Betti = {b}  χ = {chi}")
# triángulo lleno           Betti = [1, 0, 0]  χ = 1
# borde del triángulo       Betti = [1, 1]  χ = 0
# dos círculos              Betti = [2, 2]  χ = 0
# superficie del tetraedro  Betti = [1, 0, 1]  χ = 2
# toro de 7 vértices        Betti = [1, 2, 1]  χ = 0
```

Las χ que imprime este código coinciden con las que la clase 02 obtuvo contando símplices, tal como dice la fórmula de Euler–Poincaré. Esta forma de calcular rangos con XOR es la misma idea que usan las bibliotecas reales de homología persistente, solo que ellas aprovechan que las matrices tienen muy pocos unos.

## 8. Ejercicios

1. Escribe el borde del tetraedro [a, b, c, d] en Z_2.
2. Comprueba a mano que ∂∂[a, b, c, d] = 0.
3. El borde de un cuadrado tiene vértices 0, 1, 2, 3 y aristas [0, 1], [1, 2], [2, 3], [0, 3]. Escribe la matriz de ∂_1, calcula su rango y obtén b_0 y b_1.
4. Agrega al cuadrado del ejercicio 3 la diagonal [0, 2] y los triángulos [0, 1, 2] y [0, 2, 3]. ¿Qué números de Betti esperas? Compruébalo con el código.
5. Usa el código con la figura ocho de la clase 02. ¿Cuántos agujeros tiene? Comprueba que χ = b_0 − b_1.
6. La superficie del octaedro tiene los 8 triángulos [a, b, c] con a en {0, 1}, b en {2, 3} y c en {4, 5}. Calcula sus números de Betti.
7. Un anillo, la región entre dos circunferencias, se puede armar con los triángulos [0, 1, 3], [1, 3, 4], [1, 2, 4], [2, 4, 5], [0, 2, 5] y [0, 3, 5]. Calcula sus números de Betti y explica el resultado.
8. Si a una cadena cualquiera le sumas un borde, ¿sigue siendo un ciclo? ¿Por qué decimos que eso no cambia el agujero que representa?

## 9. Respuestas razonadas

1. [b, c, d] + [a, c, d] + [a, b, d] + [a, b, c]: las cuatro caras triangulares, es decir, la superficie del tetraedro.
2. Cada arista, por ejemplo [a, b], es cara de exactamente dos de esos triángulos ([a, b, c] y [a, b, d]), así que aparece dos veces y se cancela. Lo mismo pasa con las seis aristas.
3. Con columnas 0, 1, 2, 3, las filas son 1100, 0110, 0011 y 1001. La suma de las cuatro es cero y tres cualesquiera son independientes, así que el rango es 3. Entonces b_0 = 4 − 3 = 1 y b_1 = (4 − 3) − 0 = 1: una pieza y un agujero, como el triángulo hueco.
4. Es un disco: [1, 0, 0]. La diagonal crea un segundo ciclo, pero cada triángulo rellena uno, así que b_1 = (5 − 3) − 2 = 0.
5. El código da [1, 2]: una pieza y dos agujeros, uno por cada lazo. χ = 1 − 2 = −1, igual que en la clase 02.
6. [1, 0, 1], como la superficie del tetraedro. Las dos son esferas: una pieza, ningún agujero que no se pueda rellenar y una cavidad.
7. El código da [1, 1, 0]. Una pieza; un agujero, que es la circunferencia interior [3, 4] + [4, 5] + [3, 5], porque ningún triángulo cubre el centro; y ninguna cavidad. Como el círculo, el anillo tiene χ = 0: topológicamente es un círculo "engordado".
8. Sí, si la cadena era un ciclo: ∂(z + ∂c) = ∂z + ∂∂c = 0 + 0. Sumarle un borde solo desplaza el camino a través de una región llena, y sigue rodeando el mismo agujero. Por eso la homología no cuenta ciclos, sino ciclos **módulo bordes**: dos ciclos que difieren en un borde representan el mismo agujero.

## 10. Conexión con la investigación

Los números de Betti son la base de casi todo el análisis topológico de datos. En neurociencia, Chaudhuri y colegas (2019) encontraron que la actividad de las neuronas de dirección de la cabeza vive en una forma con los números de Betti de un círculo, tanto en vigilia como en el sueño, y Gardner y colegas (2022) mostraron que la actividad de las células de rejilla vive en un toro, con Betti 1, 2, 1. En conectómica, Reimann y colegas (2017) usaron números de Betti de complejos de cliques para describir la estructura de microcircuitos de la corteza. En todos esos trabajos falta un ingrediente que todavía no vimos: los datos son puntos, no complejos, y hay que decidir a qué escala unirlos. Ese es el tema del módulo 02, la homología persistente, que junta lo que aprendiste en las tres clases de este módulo.

## Recursos para profundizar

**Gratuitos**

- [Ghrist, *Elementary Applied Topology* (capítulos en PDF)](https://www2.math.upenn.edu/~ghrist/notes.html) — explica la homología con ejemplos aplicados y prepara el paso a la persistencia (inglés).
- [Hatcher, *Algebraic Topology*](https://pi.math.cornell.edu/~hatcher/AT/ATpage.html) — la sección 2.1 desarrolla la homología simplicial con coeficientes enteros, que generaliza lo que hicimos con Z_2 (inglés).

**Libro comercial opcional**

- [Edelsbrunner y Harer, *Computational Topology: An Introduction*](https://bookstore.ams.org/mbk-69) — el capítulo IV trata la homología y su cálculo con matrices (inglés).
