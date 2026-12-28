---
title: "02 · Complejos simpliciales"
layout: default
nav_order: 2
permalink: /fundamentos/complejos-simpliciales/
parent: "01 · Fundamentos"
---
# 02 · Complejos simpliciales y la característica de Euler

**Duración sugerida:** 3 a 4 horas, repartidas en dos sesiones. La primera puede cubrir las secciones 1 a 6 y la segunda la lectura y las secciones 8 a 11.

**Requisitos previos:** clase 01; combinaciones (cuántas formas hay de elegir k elementos de n).

**Herramientas:** papel y lápices de colores; Python opcional.

## Cómo leer esta clase

Las secciones 1 a 6 construyen la estructura de datos del curso, el complejo simplicial, y su primer invariante, la característica de Euler. Calcula a mano los ejemplos de la sección 4 antes de correr el código. La sección 7 es una lectura del propio Euler, que en 1758 contó los vértices, las aristas y las caras de los poliedros y confesó que no sabía demostrar la fórmula que había encontrado. Las secciones 8 a 11 siguen esa historia: los contraejemplos que mostraron qué medía la fórmula, por qué no cambia al refinar una triangulación, cómo clasifica las superficies y cuántos vértices necesita como mínimo cada una. Al final hay diez ejercicios con respuestas razonadas.

## Qué aprenderás

- Reconocer los símplices de dimensión 0, 1, 2 y 3 y sus caras.
- Decidir si una lista de símplices forma un complejo simplicial.
- Describir una superficie, como una esfera o un toro, con una lista finita de triángulos.
- Calcular la característica de Euler y explicar por qué no depende de cómo triangules una forma.
- Ver un caso en el que la característica de Euler no basta para distinguir dos formas.
- Leer el texto de Euler sobre los poliedros y reconocer en él la fórmula χ = 2 y la diferencia entre comprobar muchos casos y demostrar.
- Explicar por qué un sólido con un túnel, como un marco de cuadro, tiene χ = 0 y no 2.
- Comprobar que subdividir un triángulo o una arista no cambia χ.
- Usar χ y la orientabilidad para identificar una superficie cerrada.
- Deducir el menor número de vértices con que se puede triangular una superficie.

## 1. Intuición: armar formas con triángulos

En la clase 01 unimos puntos con aristas y obtuvimos un grafo. Un grafo ve piezas, pero no agujeros: el hexágono de la clase pasada y un hexágono relleno tienen las mismas aristas. Para distinguirlos hay que poder decir "este espacio está lleno". La forma más simple de rellenar es con triángulos, y si queremos rellenar volúmenes, con tetraedros.

¿Por qué triángulos y no cuadrados u otros polígonos? Por dos razones. La primera es que tres puntos que no están en línea siempre determinan un triángulo plano, mientras que cuatro puntos en el espacio no siempre están en un mismo plano: un cuadrado puede quedar torcido. La segunda es que el triángulo se generaliza a cualquier dimensión de una manera uniforme: un punto, un segmento, un triángulo, un tetraedro, y después figuras de cuatro y más dimensiones que ya no podemos dibujar pero sí guardar como listas de vértices. Esa uniformidad es lo que permite escribir un solo programa que funcione en todas las dimensiones.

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

Un complejo guardado así se llama **complejo simplicial abstracto**: es solo una lista de conjuntos de vértices, sin coordenadas. La forma del espacio queda determinada por la lista, no por dónde estén los puntos. Si quieres dibujarlo, puedes poner los vértices donde quieras, siempre que los símplices no se crucen de manera indebida; un teorema clásico asegura que un complejo de dimensión d siempre se puede dibujar sin cruces en un espacio de dimensión 2d + 1. El toro de 7 vértices, por ejemplo, se puede dibujar sin cruces en el espacio de tres dimensiones, aunque encontrar las coordenadas no es fácil: lo logró Ákos Császár en 1949.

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

La palabra "invariante" aquí tiene el mismo sentido que en la clase 01: un número que no cambia cuando cambias la descripción sin cambiar la forma. El número de componentes era invariante porque estirar no rompe ni pega. La característica de Euler lo es por una razón más sutil, que la sección 9 muestra en parte y la clase 03 completa: las piezas, los agujeros y las cavidades de una forma no dependen de cómo la cortes en triángulos, y χ es una suma de esas cantidades con signos alternados.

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

## 7. Lectura: Euler cuenta los vértices, las aristas y las caras

**Contexto.** Hacia 1750, catorce años después del problema de los puentes, Euler escribió dos memorias sobre los sólidos limitados por caras planas, los poliedros. La primera, *Elementa doctrinae solidorum*, salió en 1758 en los *Novi Commentarii* de la Academia de San Petersburgo. En ella propone estudiar un sólido por su borde, igual que una figura plana se estudia por su perímetro, y cuenta tres clases de elementos del borde: los puntos, las líneas y las caras. Para las líneas en que se juntan dos caras no encontró nombre en los libros de geometría y tuvo que inventarlo: las llamó "acies", filos, la palabra de la que vienen las aristas de hoy. Con esos tres números encontró la relación que la sección 4 llama característica de Euler. La lectura tiene un valor especial porque Euler admite, con toda franqueza, que no sabe demostrarla.

> §5. El estudio de los sólidos debe dirigirse a su borde: conocido el borde que encierra al sólido por todas partes, el sólido mismo queda conocido, del mismo modo que la naturaleza de cada figura plana suele definirse por su perímetro.
>
> §6. Al borde de cualquier sólido encerrado por figuras planas pertenecen, primero, las figuras planas mismas que forman su borde, que se llaman caras; segundo, los encuentros de dos caras a lo largo de sus lados, de los que nacen los límites lineales del sólido: a estos límites, como no encuentro ningún nombre propio en los autores de estereometría, los llamaré filos; tercero, los puntos en los que concurren tres o más caras, que se llaman ángulos sólidos.
>
> §7. En cualquier sólido hay que considerar, pues, límites de tres clases: puntos, líneas y superficies, o, con nombres propios para este propósito, ángulos sólidos, filos y caras. Con estas tres clases de límites queda determinado todo el sólido. Una figura plana, en cambio, tiene solo dos clases de límites que la determinan: los puntos, o ángulos, y las líneas, o lados.
>
> §8. Como ejemplo, propóngase el cuerpo en forma de cuña ABCDEF, cuyos límites de la primera clase, o ángulos sólidos, son seis: A, B, C, D, E, F. Los límites lineales de la segunda clase, o filos, son nueve: AB, BC, CD, DA, AE, DE, BF, CF, EF. Los límites de la tercera clase, finalmente, o caras, son cinco, a saber: ABCD, ABFE, ADE, CDEF, BCF.
>
> […]
>
> §13. Para clasificar los sólidos sería superfluo añadir el número de filos a los números de caras y de ángulos sólidos, porque, como mostraré después, el número de filos queda siempre determinado por el número de caras y de ángulos sólidos, de modo que, si se dan tanto el número de caras como el de ángulos sólidos, el número de filos de cada sólido queda conocido al mismo tiempo.
>
> […]
>
> §20. Con mayor razón parecerá asombroso que, mientras los primeros elementos de la geometría plana se han elaborado con todo cuidado desde hace tanto tiempo y se han expuesto con claridad, los primeros elementos, por así decir, de la estereometría sigan envueltos en tantas tinieblas, y que no se haya encontrado a nadie que intentara sacarlos a la luz.
>
> […]
>
> Proposición IV. §33. En todo sólido encerrado por caras planas, la suma del número de ángulos sólidos y del número de caras excede en dos al número de filos.
>
> Demostración. Es decir, si como hasta ahora se pone el número de ángulos sólidos igual a S, el número de filos igual a A y el número de caras igual a H, hay que demostrar que S + H = A + 2. Me veo obligado a confesar que hasta ahora no he podido encontrar una demostración firme de este teorema; sin embargo, su verdad se reconocerá sin dificultad en todas las clases de sólidos en que se examine, de modo que la inducción que sigue pueda hacer las veces de demostración.
>
> — Leonhard Euler, *Elementa doctrinae solidorum*, *Novi Commentarii academiae scientiarum Petropolitanae* 4 (1758), pp. 110–119 (traducción propia desde el latín)

**Preguntas guía.**

1. En el §5, Euler compara el borde de un sólido con el perímetro de una figura plana. ¿Qué tienen en común esa idea y la de describir una esfera con la superficie del tetraedro, sin su interior, como en la sección 3?
2. El §7 dice que un sólido tiene tres clases de límites y una figura plana solo dos. ¿Qué números de la sección 4, n₀, n₁ y n₂, corresponden a cada una de las tres clases de Euler?
3. Comprueba la Proposición IV en la cuña del §8. ¿Y en el cubo?
4. En el §13, Euler dice que el número de filos no aporta información nueva si ya conoces los otros dos. ¿Qué parte de la Proposición IV justifica esa afirmación?
5. Euler llama "inducción" a revisar muchos casos y ver que la fórmula se cumple. ¿Por qué eso no es una demostración? Piensa en lo que pasaría si un sólido raro la violara. La sección 8 cuenta que ese sólido existe.

**Comentario.** La confesión de Euler en la demostración de la Proposición IV es uno de los pasajes más honestos de la historia de las matemáticas. Euler había comprobado la fórmula en pirámides, prismas, cuñas y en los cinco sólidos regulares, y estaba convencido de que era cierta para todos. Pero sabía distinguir entre estar convencido y haberlo probado, y lo dijo. Poco después, en una segunda memoria, propuso una demostración que consistía en ir cortando esquinas del sólido sin cambiar el valor de S − A + H. La idea era buena, pero tenía huecos, y cerrar esos huecos ocupó a los matemáticos durante más de un siglo.

Hay un detalle que conviene notar: Euler ya había dejado de mirar los ángulos y las longitudes. Su fórmula no dice nada del tamaño de las caras ni de lo inclinadas que estén; solo cuenta cuántas hay de cada clase. Es el mismo gesto de los puentes de Königsberg, ahora aplicado a los sólidos, y por eso la fórmula se considera uno de los primeros resultados de la topología. La característica de Euler de la sección 4, χ = n₀ − n₁ + n₂, es la fórmula de la Proposición IV reescrita: S − A + H = 2.

El §13 también merece atención. Euler dice que dos números bastan para conocer el tercero. En el lenguaje de la clase 01, eso significa que la combinación S − A + H es un invariante que no depende de la forma particular del sólido, sino de algo más profundo que todos los poliedros convexos comparten. Hoy sabemos que ese algo es ser, topológicamente, una esfera, y que la característica de Euler de la esfera es 2.

## 8. Pruebas y contraejemplos

Euler no fue el primero en ver la relación. René Descartes escribió, hacia 1630, unas notas sobre los poliedros que contienen un resultado equivalente, aunque expresado con ángulos. Las notas se perdieron y solo se recuperaron en el siglo XIX, en una copia que Leibniz había hecho a mano, así que no influyeron en Euler. La primera demostración completa para los poliedros convexos la dio Adrien-Marie Legendre en 1794, proyectando el poliedro sobre una esfera y sumando las áreas de los triángulos esféricos que resultan. Augustin Cauchy publicó en 1813 otra prueba, más combinatoria: quitar una cara, aplastar el resto sobre el plano y triangular.

En 1813 también, Simon Lhuilier, un matemático suizo, mostró que la fórmula falla para algunos sólidos que nadie había mirado con cuidado. El más conocido es un **marco de cuadro**: un bloque cuadrado con un agujero cuadrado en el centro, que lo atraviesa de lado a lado. Si lo armas con cuatro prismas, tiene 16 vértices, 32 aristas y 16 caras, y entonces S − A + H = 16 − 32 + 16 = 0, no 2. Lhuilier encontró también sólidos con una cavidad interior y otros con caras en forma de anillo, y para cada caso dio una fórmula corregida.

La lección es que la fórmula de Euler no es una propiedad de "los poliedros" en general, sino de los que tienen la forma de una esfera. El marco de cuadro tiene la forma de un toro, y la característica del toro es 0, como la del toro de 7 vértices de la sección 4. Lejos de arruinar la fórmula, los contraejemplos de Lhuilier mostraron qué medía realmente: no una propiedad de los sólidos, sino de su forma topológica. La historia de cómo cada demostración fallida se corrigió con un contraejemplo, y cada contraejemplo afinó el enunciado, la contó Imre Lakatos en un libro famoso de 1976, *Proofs and Refutations*, que sigue siendo una de las mejores introducciones a cómo se hacen de verdad las matemáticas.

## 9. Por qué χ no cambia al subdividir

La sección 4 afirma que χ no depende de la triangulación. Una demostración completa necesita la homología de la clase 03, pero hay una parte del argumento que se puede ver ya, y que es la que Euler intentaba en su segunda memoria. La idea es mostrar que las operaciones básicas que cambian una triangulación sin cambiar la forma no cambian χ.

La primera operación es **subdividir un triángulo**: poner un vértice nuevo en su interior y unirlo con las tres esquinas. Se agregan un vértice y tres aristas, y el triángulo original se reemplaza por tres, así que hay dos triángulos más. El cambio en χ es 1 − 3 + 2 = 0. Es el ejemplo a mano de la sección 4.

La segunda es **subdividir una arista**: poner un vértice nuevo en medio de una arista que está en dos triángulos. La arista se parte en dos, y cada uno de los dos triángulos que la contienen se parte en dos con una arista nueva que va del vértice nuevo a la esquina opuesta. Se agregan un vértice, tres aristas, una por la partición y dos por los triángulos, y dos triángulos. Otra vez, 1 − 3 + 2 = 0.

Cualquier triangulación más fina de la misma forma se puede obtener, con más cuidado del que cabe aquí, combinando operaciones de este tipo y sus inversas. Lo difícil, y lo que tardó hasta el siglo XX en resolverse, es demostrar que dos triangulaciones cualesquiera de la misma forma tienen una subdivisión común. Para las superficies es cierto, pero en dimensiones altas puede fallar, como mostró John Milnor en 1961, lo cual no rompe la invariancia de χ porque la homología la prueba por otro camino. El mensaje práctico es claro: puedes refinar una malla tanto como quieras, y χ te dirá siempre lo mismo.

## 10. Superficies: la clasificación

Una **superficie cerrada** es un espacio que, cerca de cada punto, se parece a un pedazo de plano, y que no tiene borde. En un complejo simplicial, eso se reconoce por una regla local: cada arista está en exactamente dos triángulos, y los triángulos que rodean a cada vértice forman un ciclo. La esfera y el toro de la sección 3 cumplen las dos condiciones, como lo comprueba la nota al final de la sección 6 para el toro.

Uno de los grandes resultados del siglo XIX dice que las superficies cerradas se pueden clasificar por completo con dos datos: su característica de Euler y si son **orientables**, es decir, si tienen dos caras distinguibles, como una pelota tiene un adentro y un afuera. Una superficie orientable es una esfera con g asas, como una dona tiene una y un pretzel tiene tres, y su característica es

$$
\chi = 2 - 2g.
$$

La esfera, con g = 0, tiene χ = 2; el toro, con g = 1, tiene χ = 0; el toro de dos agujeros tiene χ = −2. Las superficies no orientables, como el **plano proyectivo** o la **botella de Klein**, no caben en el espacio de tres dimensiones sin cortarse, pero se pueden triangular sin problema. El plano proyectivo tiene una triangulación con 6 vértices, 15 aristas y 10 triángulos, así que χ = 1, un número impar que ninguna superficie orientable puede tener. La botella de Klein tiene χ = 0, igual que el toro, y la orientabilidad es lo único que las distingue.

La primera clasificación la esbozó August Möbius en la década de 1860, y la primera demostración rigurosa la publicaron Max Dehn y Poul Heegaard en 1907, con una versión completa de Henry Brahana en 1921. Para este curso, lo importante es lo que dice en la práctica: si tus datos forman una superficie cerrada y sabes si es orientable, χ te dice exactamente cuál es. En dimensiones más altas no hay una clasificación tan sencilla, y por eso hace falta la información más fina de los números de Betti.

## 11. ¿Cuántos vértices hacen falta?

La sección 3 dice que el toro de 7 vértices usa el menor número posible de vértices. Ahora se puede demostrar, con una cuenta en la línea del §21 de Euler, donde prueba que el número de aristas es la mitad del número de ángulos planos.

En una superficie cerrada triangulada, cada triángulo tiene tres aristas y cada arista está en dos triángulos, así que 3n₂ = 2n₁. Sustituyendo n₂ = 2n₁/3 en χ = n₀ − n₁ + n₂ se obtiene χ = n₀ − n₁/3, o sea n₁ = 3(n₀ − χ). Por otro lado, entre n₀ vértices no puede haber más aristas que pares de vértices, así que n₁ es como mucho n₀(n₀ − 1)/2. Juntando las dos cosas:

$$
3(n_0 - \chi) \le \frac{n_0(n_0 - 1)}{2}
\quad\Longleftrightarrow\quad
n_0^2 - 7n_0 + 6\chi \ge 0 .
$$

Para la esfera, χ = 2, la desigualdad se cumple a partir de n₀ = 4, y el tetraedro tiene justo 4 vértices. Para el toro, χ = 0, la desigualdad dice n₀(n₀ − 7) ≥ 0, es decir, n₀ ≥ 7: no hay toro triangulado con menos de 7 vértices, y el de la sección 3 usa exactamente esos. En ese caso la desigualdad es una igualdad, lo que significa que cada par de vértices está unido por una arista: el toro de 7 vértices contiene el grafo completo de 7 vértices. Esta cuenta la hizo Percy Heawood en 1890, en un trabajo sobre cuántos colores hacen falta para pintar un mapa dibujado en una superficie.

## 12. Ejercicios
1. ¿Cuántas caras de cada dimensión tiene un símplice de dimensión 4 (cinco vértices)?
2. ¿La colección [0, 1, 2], [0, 1], [1, 2] es un complejo simplicial? Si no, ¿qué falta?
3. Un cuadrado lleno se puede partir en dos triángulos, [0, 1, 2] y [0, 2, 3]. Cuenta vértices, aristas y triángulos y calcula χ. ¿Coincide con el triángulo lleno?
4. El octaedro tiene 6 vértices, 12 aristas y 8 triángulos. ¿Qué forma tiene su superficie según χ?
5. Calcula χ del tetraedro sólido, es decir, la superficie más el tetraedro [0, 1, 2, 3] del interior.
6. Dos triángulos que se tocan solo en un vértice, [0, 1, 2] y [0, 3, 4], forman un "moño". Calcula χ y compáralo con dos triángulos separados.
7. Usa el código para calcular χ de la figura ocho: dos círculos que comparten el vértice 0, con aristas [0, 1], [1, 2], [0, 2], [0, 3], [3, 4] y [0, 4].
8. Comprueba la Proposición IV de Euler en la cuña del §8 y en el icosaedro, que tiene 12 vértices, 30 aristas y 20 caras.
9. El marco de cuadro de la sección 8 tiene 16 vértices, 32 aristas y 16 caras. Calcula χ. ¿Qué superficie es, según la sección 10, si sabes que es orientable?
10. Usa la desigualdad de la sección 11 para encontrar el menor número de vértices de una triangulación del plano proyectivo, que tiene χ = 1. Luego comprueba con el código que los triángulos [0, 1, 2], [0, 2, 3], [0, 3, 4], [0, 4, 5], [0, 5, 1], [1, 2, 4], [2, 3, 5], [3, 4, 1], [4, 5, 2] y [5, 1, 3] dan χ = 1.

## 13. Respuestas razonadas
1. Con 5 vértices: 5 vértices, C(5, 2) = 10 aristas, C(5, 3) = 10 triángulos, C(5, 4) = 5 tetraedros y el propio símplice. Comprobación: 5 − 10 + 10 − 5 + 1 = 1, como todo símplice lleno.
2. No: falta la arista [0, 2] y los vértices [0], [1] y [2]. Con `cerrar` se agregan solos.
3. 4 vértices, 5 aristas (los cuatro lados y la diagonal) y 2 triángulos: χ = 4 − 5 + 2 = 1. Coincide con el triángulo lleno porque los dos son discos.
4. χ = 6 − 12 + 8 = 2: es una esfera, como la superficie del tetraedro. Con la característica de Euler no se distinguen, y está bien, porque topológicamente son la misma forma.
5. 4 − 6 + 4 − 1 = 1. Rellenar el interior lo convierte en una bola sólida, que se comporta como un punto: χ = 1, igual que un disco.
6. 5 vértices, 6 aristas y 2 triángulos dan χ = 1. Dos triángulos separados tienen 6, 6 y 2, así que χ = 2. Compartir un vértice unió dos piezas en una, y χ bajó en uno.
7. `contar` da [5, 6] y χ = −1. Dos círculos separados tienen χ = 0 + 0 = 0; pegarlos en un vértice convierte dos vértices en uno, así que χ baja en uno y queda −1.
8. En la cuña: S = 6, A = 9 y H = 5, y 6 + 5 = 11 = 9 + 2. En el icosaedro: 12 + 20 = 32 = 30 + 2. En los dos casos χ = S − A + H = 2, como en toda superficie con forma de esfera.
9. χ = 16 − 32 + 16 = 0. Una superficie orientable con χ = 0 tiene 2 − 2g = 0, o sea g = 1: es un toro, una esfera con un asa. El agujero del marco es justo el asa.
10. Con χ = 1 la desigualdad es n₀² − 7n₀ + 6 ≥ 0, que se factoriza como (n₀ − 1)(n₀ − 6) ≥ 0. Como una superficie necesita más de un vértice, la condición es n₀ ≥ 6. La triangulación dada usa 6 vértices, y `contar` da [6, 15, 10], así que χ = 6 − 15 + 10 = 1. También aquí la desigualdad es una igualdad, 15 = 6 × 5 / 2: cada par de vértices está unido por una arista.

## 14. Conexión con la investigación
Los complejos simpliciales son la forma estándar de guardar mallas en gráficos por computadora y en simulaciones de elemento finito, y son el punto de partida de toda biblioteca de análisis topológico de datos. En neurociencia aparecen de manera natural: si un grupo de neuronas se activa siempre junto, se puede tratar a ese grupo como un símplice. Con esa idea, Curto e Itskov (2008) mostraron que los patrones de coactivación de las células de lugar del hipocampo bastan para reconstruir la forma del ambiente que recorre el animal. La próxima clase convierte un complejo en matrices de ceros y unos para contar sus piezas y agujeros uno por uno.

La característica de Euler tiene aplicaciones muy concretas en el análisis de imágenes. En una imagen binaria, como una radiografía umbralizada o un corte de un material poroso, χ se puede calcular sumando contribuciones locales de cuadros de 2 × 2 píxeles, sin recorrer toda la imagen, y da el número de piezas menos el número de agujeros. Esa cuenta se usa para medir la conectividad del hueso trabecular en estudios de osteoporosis y la estructura de los poros en rocas y materiales. En cosmología, la característica de Euler de las regiones donde la densidad de materia supera un umbral, calculada para muchos umbrales, es una de las estadísticas con que se compara la distribución de galaxias observada con la que predicen los modelos.

## Recursos para profundizar

**Texto completo de la lectura (gratuito, dominio público)**

- [Euler, *Elementa doctrinae solidorum* (1758), en el Euler Archive](https://scholarlycommons.pacific.edu/euler-works/230) — facsímil del original en latín; la Proposición IV está en la página 119 de la revista.

**Gratuitos**

- [Ghrist, *Elementary Applied Topology* (capítulos en PDF)](https://www2.math.upenn.edu/~ghrist/notes.html) — trata los complejos simpliciales y la característica de Euler con muchos ejemplos aplicados (inglés).
- [Hatcher, *Algebraic Topology*](https://pi.math.cornell.edu/~hatcher/AT/ATpage.html) — la sección 2.1 construye la homología simplicial con todo rigor (inglés).

**Libro comercial opcional**

- [Edelsbrunner y Harer, *Computational Topology: An Introduction*](https://bookstore.ams.org/mbk-69) — los capítulos II y III tratan superficies y complejos desde los algoritmos (inglés).
