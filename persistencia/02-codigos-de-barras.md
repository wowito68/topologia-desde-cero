---
title: "02 · Filtraciones y códigos de barras"
layout: default
nav_order: 2
permalink: /persistencia/codigos-de-barras/
parent: "02 · Persistencia"
---
# 02 · Filtraciones y códigos de barras: el algoritmo de la homología persistente

**Duración sugerida:** 3 a 4 horas, repartidas en dos sesiones. La primera puede cubrir las secciones 1 a 6 y la segunda la lectura y las secciones 8 a 11.

**Requisitos previos:** clase 01 de este módulo; clase 03 del módulo 01.

**Herramientas:** papel y lápiz; Python recomendado.

## Cómo leer esta clase

Las secciones 1 a 6 presentan la idea central del módulo: seguir todos los rasgos de una nube mientras la escala crece y anotar cuándo nace y cuándo muere cada uno. Haz a mano el rectángulo de la sección 4 antes de leer el algoritmo. La sección 7 es una lectura de Henri Poincaré sobre el "continuo físico", el que nos dan los sentidos, en el que A no se distingue de B ni B de C pero sí A de C. Las secciones 8 a 11 completan la herramienta: cómo separar las barras largas de las cortas, cómo usar una función cualquiera en lugar de una distancia, por qué el resultado siempre es una lista de barras y cómo lo calculan rápido los programas reales. Al final hay diez ejercicios con respuestas razonadas.

## Qué aprenderás

- Ordenar los símplices de un complejo de Vietoris–Rips en una **filtración**.
- Explicar qué significa que un rasgo nazca y muera a cierta escala.
- Calcular la homología persistente con la reducción de la matriz de borde.
- Leer un **código de barras** y relacionar sus barras de dimensión 0 con los grupos de la clase 01 del módulo 01.
- Leer el texto de Poincaré sobre el continuo físico y relacionarlo con la escala y con las barras cortas.
- Distinguir barras largas de barras cortas y medir su persistencia de dos maneras.
- Calcular la persistencia de una función, como la altura de un terreno, y leer sus barras como lagos y pasos.
- Explicar qué garantiza el teorema de estructura y por qué no hay código de barras con dos parámetros.

## 1. Intuición: una película en lugar de una foto

La clase anterior mostró que cada escala cuenta una historia distinta. En lugar de elegir una, imagina una película: ε empieza en 0 y crece poco a poco. Los símplices aparecen uno por uno y nunca desaparecen. Algunos rasgos, una pieza o un agujero, aparecen en una escala y se borran en otra. Anotar cuándo **nace** y cuándo **muere** cada rasgo es la homología persistente.

La idea se desarrolló en varios grupos a la vez a finales de la década de 1990. Patrizio Frosini y sus colaboradores en Italia estudiaban funciones de tamaño para reconocer formas, Vanessa Robins en Australia estudiaba la persistencia en conjuntos fractales, y Herbert Edelsbrunner, David Letscher y Afra Zomorodian, en Estados Unidos, buscaban simplificar la topología de mallas tridimensionales quitando los agujeros pequeños. El nombre "código de barras" lo popularizó Robert Ghrist en un artículo de 2008, y hoy es la manera estándar de presentar el resultado.

## 2. Filtración

Una **filtración** es una lista de complejos, cada uno contenido en el siguiente. Para Vietoris–Rips, cada símplice recibe un **valor**: la longitud de su arista más larga, que es la escala en la que aparece. Los vértices tienen valor 0. Al ordenar los símplices por valor, y a igual valor primero los de dimensión menor, cada símplice aparece después de todas sus caras.

## 3. Nacer y morir

Cuando se agrega un símplice σ de dimensión k, pasa una de dos cosas:

- Su borde ya era un borde en el complejo anterior, o era cero: σ **crea** un ciclo nuevo de dimensión k. Una arista que cierra un circuito crea un agujero; un vértice crea una pieza.
- Su borde era un ciclo que todavía no estaba relleno: σ **mata** a ese ciclo. Una arista que une dos piezas mata a una de ellas; un triángulo que tapa un agujero lo mata.

Cuando dos piezas se unen, muere la más joven. A esta regla se le llama **principio del anciano**, y hace que cada rasgo tenga un nacimiento y una muerte bien definidos. El resultado es una lista de **barras** [nace, muere). Un rasgo que nunca muere tiene una barra infinita.

El nombre del principio viene de una imagen familiar. Piensa en dos familias que se casan: la nueva familia lleva el apellido de la más antigua, y el de la más joven desaparece. Elegir siempre al más viejo como sobreviviente no es una convención caprichosa: así cada barra mide cuánto vivió de verdad el rasgo que representa, y el rasgo más antiguo, el que nació primero, conserva la barra más larga. Cuando dos rasgos nacen a la misma escala, el empate se resuelve con el orden fijo de los símplices, y el código de barras no cambia.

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

## 7. Lectura: Poincaré y el continuo físico

**Contexto.** Antes de escribir el "Analysis situs", Henri Poincaré publicó en 1893, en el primer número de la *Revue de métaphysique et de morale*, un ensayo corto titulado "Le Continu mathématique". Nueve años después lo reutilizó, casi palabra por palabra, como segundo capítulo de *La Science et l'Hypothèse*. El ensayo pregunta de dónde viene la idea de continuo, la recta de los números reales, y responde con un experimento de psicología: los umbrales de discriminación que había estudiado Gustav Fechner. Poincaré llama "continuo físico" a lo que nos dan los sentidos y "continuo matemático" a lo que inventamos para no contradecirnos. La distinción ilumina un problema central de la homología persistente: qué diferencias son reales y cuáles son solo el límite de nuestro instrumento.

> Se llega entonces a preguntarse si la noción de continuo matemático no se saca simplemente de la experiencia. Si así fuera, los datos brutos de la experiencia, que son nuestras sensaciones, serían susceptibles de medida. […] Se ha observado, por ejemplo, que un peso A de 10 gramos y un peso B de 11 gramos producían sensaciones idénticas, que el peso B tampoco podía distinguirse de un peso C de 12 gramos, pero que se distinguía fácilmente el peso A del peso C. Los resultados brutos de la experiencia pueden expresarse, pues, con las relaciones siguientes: A = B, B = C, A < C, que pueden considerarse la fórmula del continuo físico.
>
> Hay ahí un desacuerdo intolerable con el principio de contradicción, y la necesidad de hacerlo cesar es lo que nos ha obligado a inventar el continuo matemático. Hay que concluir, pues, que esta noción ha sido creada de pies a cabeza por el espíritu, pero que la experiencia le dio la ocasión. No podemos creer que dos cantidades iguales a una misma tercera no sean iguales entre sí, y así llegamos a suponer que A es distinto de B y B de C, pero que la imperfección de nuestros sentidos no nos permite distinguirlos.
>
> Hasta aquí podría bastarnos, para dar cuenta de los hechos, intercalar entre A y B un pequeño número de términos que seguirían siendo discretos. ¿Qué sucede ahora si recurrimos a algún instrumento para suplir la debilidad de nuestros sentidos, si por ejemplo usamos un microscopio? Términos que no podíamos distinguir, como eran hace un momento A y B, nos aparecen ahora como distintos; pero entre A y B, ya distintos, se intercalará un término nuevo D que no podremos distinguir ni de A ni de B. A pesar de los métodos más perfeccionados, los resultados brutos de nuestra experiencia presentarán siempre los caracteres del continuo físico, con la contradicción que le es inherente.
>
> […]
>
> Hasta aquí solo me he ocupado del orden en que se disponen nuestros términos. Pero eso no basta para la mayor parte de las aplicaciones. Hay que aprender a comparar el intervalo que separa dos términos cualesquiera con el que separa otros dos. Solo con esta condición el continuo se vuelve una magnitud medible.
>
> — Henri Poincaré, "Le Continu mathématique", *Revue de métaphysique et de morale* 1 (1893), pp. 29–33 (traducción propia desde el francés)

**Preguntas guía.**

1. En la fórmula A = B, B = C, A < C, el signo = quiere decir "no se distinguen". ¿Qué relación de la clase 01 del módulo 01 se comporta igual: es cierta entre vecinos pero no pasa de un vecino a otro?
2. Si unes con una arista los pesos que no se distinguen, con un umbral de 1 gramo, ¿qué grafo obtienes con los pesos 10, 11 y 12? ¿Cuántas componentes tiene? ¿Qué dice eso de la relación "estar en la misma componente"?
3. Poincaré dice que el microscopio separa A de B pero hace aparecer un término nuevo D entre ellos. Traduce esa frase al lenguaje de las escalas: ¿qué pasa con la estructura de una nube de puntos cuando bajas ε?
4. El último párrafo distingue entre el orden de los términos y la medida de sus intervalos. ¿Qué parte de un código de barras depende solo del orden en que aparecen los símplices, y qué parte depende de los valores de las escalas?
5. ¿Qué sería, en un código de barras, el equivalente de una diferencia "que la imperfección de nuestros sentidos no nos permite distinguir"?

**Comentario.** La "fórmula del continuo físico" es un retrato exacto de lo que hace el complejo de Vietoris–Rips a una escala fija. Dos puntos a distancia menor que ε quedan unidos, y para el complejo son "iguales", indistinguibles. Pero la relación no es transitiva: A puede estar cerca de B y B cerca de C sin que A esté cerca de C. Poincaré veía en eso una contradicción intolerable, y la resolvió inventando el continuo matemático. La topología la resuelve de otro modo, con la noción de componente conexa: A, B y C están en la misma componente aunque A y C no se toquen, porque se puede pasar de uno a otro por B. La componente es la cerradura transitiva de la relación de cercanía, y es exactamente lo que cuentan las barras de dimensión 0.

El microscopio de Poincaré es la escala ε que baja. Al bajarla, lo que parecía una sola cosa se separa en varias, y aparecen detalles nuevos que antes estaban confundidos. Nunca se llega a una escala "verdadera" en la que todo quede claro, porque siempre hay un término intermedio que no se distingue de sus vecinos. Esa es la razón profunda de la homología persistente: en lugar de buscar la escala correcta, que según Poincaré no existe, se registra cómo cambia la estructura al variar la escala. Un rasgo que sobrevive en un intervalo largo de escalas no depende de dónde pongamos el microscopio, y por eso merece crédito.

La pregunta 5 tiene una respuesta concreta: una barra muy corta. Un agujero que nace en 0.50 y muere en 0.52 es una diferencia que solo se ve con un microscopio muy preciso, y que un poco de ruido en los datos puede crear o destruir. La clase 03 de este módulo convierte esta intuición en un teorema: las barras cortas son las que el ruido puede mover, y las largas son las que sobreviven.

## 8. Barras largas y barras cortas

El ejemplo del rectángulo tiene una sola barra de dimensión 1. Con datos reales, el código de barras suele tener muchas, y la tarea es separar las que describen la forma de las que vienen del ruido.

Para verlo, toma dieciséis puntos sobre un círculo de radio 1, cada uno movido hacia adentro o hacia afuera hasta un 15 %, de forma irregular. Con el código de la sección 6, el código de barras de dimensión 1 tiene una sola barra, de 0.456 a 1.668: el círculo es claramente visible durante un intervalo de más de una unidad. Las barras de dimensión 0, en cambio, mueren todas entre 0.34 y 0.45, cuando los vecinos se van uniendo, salvo la infinita. El contraste es el que se busca: muchas barras cortas, casi iguales entre sí, y una barra larga que destaca.

¿Cómo se mide "largo"? La medida más común es la **persistencia**, la diferencia muere − nace. Para el complejo de Vietoris–Rips también se usa a veces el cociente muere / nace, porque es más justo con los rasgos que aparecen a escalas grandes: una barra de 10 a 11 dura una unidad, igual que una de 1 a 2, pero la segunda dobla su escala y la primera solo la aumenta un diez por ciento. El ejercicio 10 compara las dos medidas en el cuadrado y el rectángulo.

No hay un umbral universal que separe las barras largas de las cortas. En la práctica se compara el código de barras con el de datos sin forma, por ejemplo puntos tomados al azar en una región del mismo tamaño, o se repite el cálculo con submuestras de los datos y se mira qué barras se mantienen. Una barra que aparece en casi todas las submuestras y destaca sobre las de los datos al azar es la que suele reportarse como un rasgo real.

## 9. La persistencia de una función

Hasta ahora la filtración venía de una nube de puntos y una escala. Pero cualquier función sirve para ordenar los símplices. Si tienes una función f definida en los vértices de un complejo, por ejemplo la altura de un terreno en cada punto de una malla, le das a cada símplice el valor máximo de f en sus vértices, y la filtración va agregando primero lo más bajo. Es como inundar el terreno: el agua sube y los complejos son las regiones cubiertas.

Con una función, las barras de dimensión 0 tienen una lectura geográfica muy clara. Cada **mínimo local** de f hace nacer una pieza, un lago. Cuando el agua llega a un **paso de montaña** entre dos lagos, los lagos se unen, y por el principio del anciano muere el más reciente, el del fondo más alto. La barra de ese lago va de la altura de su fondo a la altura del paso: mide qué tan profundo es el valle comparado con lo que lo separa de su vecino. Esta forma de contar mínimos y pasos tiene una historia larga. Arthur Cayley en 1859 y James Clerk Maxwell en 1870 publicaron artículos sobre las líneas de nivel de un terreno, en los que contaban cimas, fondos y pasos y encontraron relaciones entre esos números que hoy reconocemos como casos de la fórmula de Euler. Marston Morse convirtió esas ideas, en la década de 1920, en una teoría completa.

Un ejemplo en una dimensión. Toma la función que en los puntos 0, 1, …, 7 de una recta vale 3, 1, 4, 1, 5, 9, 2, 6, con aristas entre puntos consecutivos. Los mínimos locales están en los puntos 1 y 3, con valor 1, y en el 6, con valor 2. Los dos primeros se unen cuando el agua llega a 4, la altura del punto 2 que los separa, y muere uno de ellos: la barra es [1, 4). El tercero se une al resto cuando el agua pasa por el 9 del punto 5: la barra es [2, 9). El lago más antiguo nunca muere: [1, ∞). Los demás puntos, como el 0, con valor 3, se suman a un lago en cuanto aparecen y no dejan barra. El ejercicio 7 pide comprobarlo con el código.

Esta idea, la **persistencia de subniveles**, es la que se usa para estudiar imágenes, donde f es la intensidad de cada píxel, y señales en el tiempo, donde f es la señal misma. Una barra larga en una imagen es una mancha oscura bien separada de su entorno; en una señal, un valle profundo.

## 10. Por qué siempre salen barras

Que la persistencia se pueda resumir en una lista de intervalos no es evidente. Detrás hay un teorema de álgebra. A cada escala ε le corresponde un espacio vectorial, la homología de dimensión k de VR(ε), y entre dos escalas ε ≤ ε′ hay una función lineal que lleva cada ciclo de la primera al ciclo que representa en la segunda. Esa familia de espacios y funciones se llama **módulo de persistencia**.

El **teorema de estructura** dice que todo módulo de persistencia de una filtración finita se descompone, de manera única salvo el orden, en piezas elementales, cada una de las cuales es un ciclo que vive en un intervalo de escalas y en ningún otro. Esas piezas son las barras. Afra Zomorodian y Gunnar Carlsson lo probaron en 2005 usando la clasificación de los módulos sobre un anillo de polinomios, el mismo resultado de álgebra que clasifica las matrices por su forma de Jordan. William Crawley-Boevey extendió el teorema en 2015 a familias de escalas continuas, no solo finitas.

Este teorema explica dos cosas. La primera es por qué el algoritmo de la sección 5 no depende de las decisiones que toma al reducir: aunque los ciclos representantes cambien, la lista de barras es siempre la misma. La segunda es por qué la idea no se generaliza fácilmente a dos parámetros. Si la filtración depende de dos escalas a la vez, por ejemplo la distancia y la densidad de los puntos, el módulo ya no se descompone en intervalos, y no existe un "código de barras" tan sencillo. La persistencia con varios parámetros es hoy una de las áreas más activas del campo.

## 11. Cómo se hace rápido

El algoritmo de la sección 5 recorre una matriz con una columna por símplice, y en Vietoris–Rips el número de símplices crece de manera explosiva. Los programas modernos usan tres ideas para calcular solo lo necesario.

La primera se llama **limpieza**, propuesta por Chao Chen y Michael Kerber en 2011. Si la columna de un símplice τ de dimensión k + 1 tiene como más bajo al símplice σ de dimensión k, ya se sabe que σ no crea un rasgo sino que es el más bajo de alguien, así que su propia columna se puede poner en cero sin reducirla. Procesando las dimensiones de arriba hacia abajo, una gran parte de las columnas se limpian sin trabajo.

La segunda es calcular la **cohomología** en lugar de la homología. La cohomología es una versión dual que da exactamente el mismo código de barras, como mostraron Vin de Silva, Dmitriy Morozov y Mikael Vejdemo-Johansson en 2011, pero cuya reducción suele necesitar muchas menos operaciones para los complejos de Vietoris–Rips.

La tercera es **no construir la matriz**. Ripser, el programa que Ulrich Bauer describió en 2021, genera cada columna en el momento en que la necesita, a partir de las distancias, y la desecha cuando ya no hace falta. Combinando las tres ideas, Ripser calcula en segundos códigos de barras que con la reducción directa tardarían horas, y es la herramienta que usa el módulo 05 de este curso.

## 12. Ejercicios
1. Calcula a mano el código de barras de tres puntos en línea recta, en 0, 1 y 3.
2. Para el cuadrado de lado 1, ¿qué barras de dimensión 1 esperas? Comprueba con el código.
3. ¿Por qué en el rectángulo nace el agujero en 2 y no en 1?
4. Agrega un quinto punto en el centro del rectángulo, en (1, 0.5). ¿Qué crees que pasa con la barra de dimensión 1? Compruébalo con el código.
5. Explica por qué la reducción solo puede sumar columnas de la izquierda a columnas de la derecha.
6. Si una nube tiene n puntos, ¿cuántas barras de dimensión 0 tiene su código de barras, contando la infinita?
7. Usa la función `persistencia` con una filtración hecha a mano para la función de la sección 9: los vértices 0 a 7 con valores 3, 1, 4, 1, 5, 9, 2, 6 y las aristas entre vecinos con el valor mayor de sus extremos. ¿Coinciden las barras con las de la sección 9?
8. Con el umbral de 1 gramo de la lectura, los pesos 10, 11 y 12 forman una nube de tres puntos en la recta. Calcula su código de barras de dimensión 0. ¿En qué escala A y C quedan en la misma pieza aunque no estén unidos directamente?
9. Agrega a los dieciséis puntos del círculo ruidoso de la sección 8 un punto en el centro, en (0, 0). ¿Qué esperas que pase con la barra de dimensión 1? Relaciónalo con el ejercicio 4.
10. Calcula la persistencia muere − nace y el cociente muere / nace de la barra de dimensión 1 del cuadrado de lado 1 y de la del rectángulo de 2 por 1. ¿Cuál agujero es "más robusto" según cada medida?

## 13. Respuestas razonadas
1. Nacen tres piezas en 0. En ε = 1 se unen 0 y 1: muere una. En ε = 2 se unen 1 y 3: muere otra. Las barras son [0, 1), [0, 2) y [0, ∞), sin barras de dimensión 1, porque el triángulo de los tres puntos aparece en el mismo momento que la arista más larga.
2. La barra [1, 1.414): el agujero nace al cerrarse el cuarto lado y muere al llegar las diagonales con sus triángulos.
3. Con ε = 1 solo están los dos lados cortos, que no forman un circuito. El circuito se cierra con el segundo lado largo, en ε = 2.
4. El centro está a 1.118 de cada esquina. En ε = 1.118 se une a las cuatro esquinas a la vez, y los triángulos con dos esquinas a distancia 1 aparecen también. Cuando en ε = 2 se cierra el circuito exterior, los triángulos que pasan por el centro ya lo rellenan, así que la barra de dimensión 1 desaparece: un solo punto en el lugar adecuado borró el agujero. Por eso los datos ruidosos dentro de un agujero son un problema, que la clase 03 trata.
5. Porque la columna de un símplice representa lo que pasa cuando ese símplice aparece. Sumarle la columna de un símplice que todavía no existe usaría información del futuro de la filtración y cambiaría el momento en que se cierra o se rellena cada ciclo.
6. n barras: una por punto, porque cada punto nace como una pieza. Todas mueren menos una, que es la barra infinita de la única pieza que queda al final.
7. Sí. La función da [1, 4), [1, ∞) y [2, 9), todas de dimensión 0. Las demás barras tendrían largo cero, como la del punto 0, que nace en 3 y se une a su vecino en 3, y el código las descarta.
8. Las barras son [0, 1), [0, 1) y [0, ∞). Las dos aristas de largo 1 aparecen en ε = 1, y en ese momento A y C quedan en la misma pieza a través de B, aunque la arista entre A y C, de largo 2, todavía no exista. La pieza es la cerradura transitiva de la relación "no se distinguen", la que Poincaré echaba de menos.
9. El centro está a una distancia de entre 0.85 y 1.15 de los puntos del círculo. Cuando ε llega a esas distancias, el punto central se une a los del borde y los triángulos que pasan por el centro empiezan a rellenar el círculo. El código da que la barra larga se acorta a [0.456, 1.137), en lugar de llegar a 1.668, y que aparece además una barra corta, de 0.851 a 1.118, mientras el centro se va uniendo al borde por partes. Como en el ejercicio 4, un solo punto en el lugar adecuado tapa el agujero antes de tiempo. La clase 03 muestra cómo medir cuánto puede mover el código de barras un cambio como este.
10. El cuadrado: 1.414 − 1 = 0.414 y 1.414 / 1 = 1.414. El rectángulo: 2.236 − 2 = 0.236 y 2.236 / 2 = 1.118. Con las dos medidas el agujero del cuadrado es más robusto. Con la diferencia gana por 0.18; con el cociente, la ventaja es más clara, porque el agujero del rectángulo apenas sobrevive un 12 % de aumento de la escala, mientras que el del cuadrado sobrevive un 41 %.

## 14. Conexión con la investigación
El algoritmo de reducción fue propuesto por Edelsbrunner, Letscher y Zomorodian en 2002 y escrito en la forma actual de matrices por Zomorodian y Carlsson en 2005. Todos los programas modernos, como Ripser, GUDHI y PHAT, implementan esta reducción con trucos para hacerla mucho más rápida, como recorrer las columnas en otro orden o no construir la matriz entera. En neurociencia, los códigos de barras se usan para resumir la forma de la actividad de una población de neuronas: si la actividad forma un anillo, debe aparecer una barra de dimensión 1 mucho más larga que las demás, como veremos en la próxima clase.

La persistencia de funciones de la sección 9 se ha vuelto una herramienta común en el análisis de imágenes médicas y de materiales. En histología, por ejemplo, el código de barras de la intensidad de una imagen de tejido resume cuántas estructuras oscuras hay y qué tan separadas están, y se ha usado como entrada para clasificadores que distinguen tejido sano de tejido tumoral. En aprendizaje automático, las barras se convierten en vectores de tamaño fijo, con técnicas como las imágenes de persistencia o los paisajes de persistencia, para que un modelo estadístico pueda usarlas como cualquier otra característica.

## Recursos para profundizar

**Texto completo de la lectura (gratuito, dominio público)**

- [Poincaré, "Le Continu mathématique" (1893), en Wikisource](https://fr.wikisource.org/wiki/Le_Continu_math%C3%A9matique) — el ensayo completo en francés, de nueve páginas, en una transcripción revisada.

**Gratuitos**

- [Otter, Porter, Tillmann, Grindrod y Harrington, *A roadmap for the computation of persistent homology*](https://arxiv.org/abs/1506.08903) — explica el algoritmo de reducción con un ejemplo paso a paso y compara los programas que lo implementan (inglés).
- [Ghrist, *Barcodes: the persistent topology of data*](https://www.ams.org/journals/bull/2008-45-01/S0273-0979-07-01191-3/) — artículo introductorio y muy legible sobre los códigos de barras (inglés).

**Libro comercial opcional**

- [Edelsbrunner y Harer, *Computational Topology: An Introduction*](https://bookstore.ams.org/mbk-69) — el capítulo VII trata la persistencia y su algoritmo (inglés).
