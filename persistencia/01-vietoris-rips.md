---
title: "01 · El complejo de Vietoris–Rips"
layout: default
nav_order: 1
permalink: /persistencia/vietoris-rips/
parent: "02 · Persistencia"
---
# 01 · El complejo de Vietoris–Rips: de puntos a formas

**Duración sugerida:** 3 a 4 horas, repartidas en dos sesiones. La primera puede cubrir las secciones 1 a 6 y la segunda la lectura y las secciones 8 a 11.

**Requisitos previos:** módulo 01 completo.

**Herramientas:** papel, regla y compás; Python recomendado.

## Cómo leer esta clase

Las secciones 1 a 6 construyen el complejo de Vietoris–Rips y lo prueban con dos ejemplos, uno de ellos sorprendente. Calcula a mano la tabla del cuadrado antes de correr el código. La sección 7 es una lectura de Bernhard Riemann, que en 1854 distinguió entre las magnitudes que se cuentan y las que se miden, la misma distinción que separa una nube de puntos de la forma continua de la que viene. Las secciones 8 a 11 amplían la construcción: el complejo de Čech y el teorema del nervio, la elección de la distancia, las condiciones bajo las cuales una muestra recupera la forma verdadera, y complejos más pequeños que se usan con muchos datos. Al final hay diez ejercicios con respuestas razonadas.

## Qué aprenderás

- Construir el complejo de Vietoris–Rips de una nube de puntos a una escala dada.
- Explicar por qué basta conocer las distancias entre pares de puntos.
- Calcular sus números de Betti con el código del módulo 01.
- Ver con un ejemplo que la forma depende de la escala, y que algunas escalas muestran agujeros o cavidades que la nube no tiene.
- Estimar cuántos símplices produce el complejo y por qué crece tan rápido.
- Leer el pasaje de Riemann sobre lo discreto y lo continuo, y relacionarlo con el papel de la escala ε.
- Comparar los complejos de Vietoris–Rips y de Čech, y explicar por qué uno queda encerrado entre dos versiones del otro.
- Convertir correlaciones en distancias y elegir entre distancia en línea recta y distancia a lo largo de los datos.
- Explicar qué garantiza que una muestra densa recupere la forma de la que viene.

## 1. Intuición: engordar los puntos

En la clase 01 del módulo 01 unimos dos puntos si estaban a distancia menor o igual que ε, y así contamos piezas. Para ver agujeros hace falta más: hay que decidir cuándo rellenar un triángulo. La idea más simple es esta: si tres puntos están cerca **de dos en dos**, rellena el triángulo; si cuatro lo están, rellena el tetraedro, y así sucesivamente.

Una imagen ayuda. Imagina que cada punto es una gota de tinta en un papel secante, y que la tinta se va extendiendo a medida que pasa el tiempo. Al principio las gotas están separadas. Después se tocan de dos en dos y forman cadenas, que pueden cerrarse en anillos con un hueco en medio. Más tarde los huecos se llenan y todo se vuelve una sola mancha. El tiempo de la tinta es la escala ε, y la homología cuenta, en cada momento, cuántas manchas y cuántos huecos hay. La construcción de esta clase traduce esa imagen a una lista de símplices que la computadora puede manejar.

## 2. Definición

El **complejo de Vietoris–Rips** a escala ε, que escribimos VR(ε), tiene un símplice por cada grupo de puntos cuyas distancias, de dos en dos, son todas menores o iguales que ε.

Dos consecuencias importantes:

- Para construirlo solo hace falta la **matriz de distancias**. Los puntos pueden ser neuronas, palabras o imágenes, siempre que sepas medir qué tan lejos está cada par.
- Las aristas deciden todo: un grupo de puntos forma un símplice justo cuando todas sus aristas están. En el lenguaje de grafos, los símplices son los **cliques** del grafo de las aristas.

El nombre combina a dos personas que llegaron a la idea por caminos muy distintos. Leopold Vietoris, un matemático austriaco, la usó en 1927 para definir la homología de espacios métricos que no se pueden triangular, aproximándolos con complejos cada vez más finos. Eliyahu Rips, un matemático israelí, la reintrodujo en la década de 1980 para estudiar ciertos grupos infinitos a través de la geometría de sus grafos. Que la misma construcción sirva para espacios abstractos, para grupos y para datos es otra señal de que es natural.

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

## 7. Lectura: Riemann, lo discreto y lo continuo

**Contexto.** Bernhard Riemann (1826–1866) tenía veintisiete años cuando dio, el 10 de junio de 1854, la conferencia que debía presentar para obtener el derecho a enseñar en la Universidad de Gotinga. Gauss, ya anciano, había elegido el tema entre los tres que Riemann propuso, y escogió el que el joven menos esperaba: los fundamentos de la geometría. La conferencia, "Ueber die Hypothesen, welche der Geometrie zu Grunde liegen", sobre las hipótesis en que se funda la geometría, se publicó en 1868, dos años después de la muerte de Riemann, gracias a Richard Dedekind. En ella aparecen por primera vez las variedades de cualquier dimensión y la idea de medir distancias con una métrica que cambia de punto a punto, la base de la relatividad general. Pero también hay una reflexión, menos famosa, sobre la diferencia entre lo que se cuenta y lo que se mide, que es justo la que este módulo necesita.

> Estos hechos, como todos los hechos, no son necesarios, sino que solo tienen certeza empírica: son hipótesis. Se puede, pues, investigar su probabilidad, que dentro de los límites de la observación es ciertamente muy grande, y juzgar después si es admisible extenderlos más allá de los límites de la observación, tanto hacia lo inconmensurablemente grande como hacia lo inconmensurablemente pequeño.
>
> […]
>
> I.1. Los conceptos de magnitud solo son posibles donde hay un concepto general que admite distintos modos de determinación. Según haya o no, entre estos modos de determinación, un paso continuo de uno a otro, forman una variedad continua o una variedad discreta; los modos de determinación individuales se llaman, en el primer caso, puntos, y en el segundo, elementos de esa variedad. Los conceptos cuyos modos de determinación forman una variedad discreta son tan frecuentes que, para cualesquiera cosas dadas, al menos en las lenguas más cultivadas, siempre se encuentra un concepto bajo el cual están contenidas; en cambio, las ocasiones de formar conceptos cuyos modos de determinación formen una variedad continua son tan raras en la vida común que los lugares de los objetos de los sentidos y los colores son quizá los únicos conceptos simples cuyos modos de determinación forman una variedad de varias dimensiones.
>
> Las partes determinadas de una variedad, distinguidas por una característica o por un límite, se llaman cuantos. Su comparación según la cantidad se hace, en las magnitudes discretas, contando, y en las continuas, midiendo. Medir consiste en superponer las magnitudes que se comparan; para medir se requiere, pues, un medio que transporte una magnitud como patrón de la otra. Si falta, solo se pueden comparar dos magnitudes cuando una es parte de la otra, y aun entonces solo se puede decidir el más o el menos, no el cuánto.
>
> […]
>
> III.3. La pregunta sobre la validez de los supuestos de la geometría en lo infinitamente pequeño está ligada con la pregunta por el fundamento interno de las relaciones métricas del espacio. En esta pregunta, que todavía puede contarse dentro de la doctrina del espacio, se aplica la observación anterior: que en una variedad discreta el principio de las relaciones métricas ya está contenido en el concepto de esa variedad, mientras que en una continua tiene que venir de otra parte.
>
> — Bernhard Riemann, "Ueber die Hypothesen, welche der Geometrie zu Grunde liegen", *Abhandlungen der Königlichen Gesellschaft der Wissenschaften zu Göttingen* 13 (1868), plan de la investigación, I.1 y III.3 (traducción propia desde el alemán)

**Preguntas guía.**

1. Riemann dice que en una variedad discreta las cantidades se comparan contando, y en una continua midiendo. ¿Qué de las dos hace el complejo de Vietoris–Rips con una nube de puntos?
2. Según Riemann, en una variedad discreta "el principio de las relaciones métricas ya está contenido en el concepto". ¿Qué quiere decir eso para un conjunto finito de puntos? Piensa en la distancia que se obtiene contando cuántos saltos hay entre dos vértices de un grafo.
3. Una nube de puntos es discreta, pero queremos saber la forma de algo continuo, como un círculo o un toro, del que la nube es una muestra. ¿Qué papel juega la escala ε en ese paso de lo discreto a lo continuo?
4. Riemann llama "hipótesis" a los hechos de la geometría porque solo tienen certeza empírica dentro de los límites de la observación. ¿Qué es lo análogo, en el análisis de datos, a extender una conclusión "más allá de los límites de la observación"?
5. El último párrafo del I.1 dice que, sin un patrón de medida, solo se puede decidir el más o el menos, no el cuánto. ¿Qué información pierde un análisis que solo usa el orden de las distancias y no sus valores? ¿Cambia la lista de símplices de Vietoris–Rips si multiplicas todas las distancias por dos?

**Comentario.** El pasaje de Riemann pone el dedo en la tensión central del análisis topológico de datos. Lo que tenemos son datos discretos, una lista finita de puntos, y lo que queremos conocer es una forma continua, la del espacio del que vienen. En lo discreto, dice Riemann, la medida está incluida en el objeto: basta contar. En lo continuo hay que traer la medida "de otra parte". El complejo de Vietoris–Rips es una manera de traerla: la escala ε funciona como el patrón de medida que Riemann echaba de menos, y con ella decidimos qué puntos están "pegados" y cuáles no. Al variar ε, la nube discreta se convierte en una sucesión de espacios continuos, los complejos, cuya forma sí podemos estudiar con la homología.

La pregunta 5 tiene una respuesta que conviene tener a la mano. Si multiplicas todas las distancias por dos, los símplices de VR(2ε) son exactamente los de antes en VR(ε): la familia de complejos es la misma, solo que con las escalas cambiadas de nombre. Más aún, si aplicas a las distancias cualquier función creciente, la familia de complejos no cambia, solo se reetiqueta. Lo que importa es el orden en que aparecen las aristas, no sus valores exactos. Riemann diría que la familia de complejos responde al más o al menos de las distancias, y que sus valores, el cuánto, solo sirven para poner etiquetas en el eje de escalas. Esta observación es la que justifica usar la homología persistente con distancias que no son euclidianas, como las correlaciones entre neuronas de la sección 9 de esta clase.

La primera frase de la lectura, sobre la certeza empírica de las hipótesis, es una buena advertencia metodológica. Un agujero que aparece en VR(ε) para los datos que tenemos es un hecho observado. Decir que el espacio del que vienen los datos tiene ese agujero es una hipótesis, cuya probabilidad depende de cuántos puntos hay, de cuánto ruido tienen y de cuánto dura el agujero al variar ε. La clase siguiente da la herramienta para medir esa duración.

## 8. El complejo de Čech y el teorema del nervio

Vietoris–Rips no es la única manera de pasar de puntos a complejos. La más natural geométricamente es el **complejo de Čech**: pon una bola de radio r alrededor de cada punto, y forma un símplice con cada grupo de puntos cuyas bolas tienen al menos un punto en común. Lleva el nombre de Eduard Čech, que estudió construcciones de este tipo en la década de 1930.

La ventaja del complejo de Čech es un resultado llamado **teorema del nervio**: si las bolas son convexas, y lo son, el complejo de Čech tiene la misma forma, en un sentido preciso que incluye los mismos números de Betti, que la unión de todas las bolas. Así que el complejo de Čech de radio r describe exactamente la forma de la nube "engordada" r. Vietoris–Rips no tiene esa garantía, y el hexágono de la sección 4 lo muestra: la unión de bolas alrededor de seis puntos en un plano nunca puede encerrar una cavidad de dimensión 2, porque está dentro del plano, pero VR la encerró.

La desventaja del complejo de Čech es que decidir si varias bolas tienen un punto común es una cuenta geométrica, que necesita las coordenadas de los puntos y no solo sus distancias. Por eso, en la práctica, se usa más Vietoris–Rips, y se aprovecha que los dos están emparejados. Si escribimos Č(r) para el de Čech con bolas de radio r, y VR(ε) para el de Vietoris–Rips con distancias de hasta ε, se cumple

$$
\check{C}(r) \subseteq VR(2r) \subseteq \check{C}(2r).
$$

La primera inclusión es inmediata: si varias bolas de radio r se tocan en un punto, cada par de centros está a distancia de a lo más 2r. La segunda dice que si los puntos están a distancia de a lo más 2r de dos en dos, las bolas de radio 2r centradas en ellos tienen un punto común: basta tomar uno de los puntos, que está a distancia de a lo más 2r de todos los demás. La consecuencia práctica es que un agujero que dure en la familia de Vietoris–Rips durante un intervalo de escalas largo también aparece en la de Čech, y la clase 03 de este módulo convierte esa idea en un resultado de estabilidad.

## 9. Qué distancia usar

El complejo de Vietoris–Rips solo pide una matriz de distancias, y la respuesta del ejercicio 6 lo aprovecha. Pero elegir la distancia es una decisión de modelado que cambia el resultado, y conviene pensarla.

Con datos de neuronas, por ejemplo, es común partir de la **correlación** entre la actividad de cada par de neuronas, un número entre −1 y 1. Para convertirla en distancia se usa a menudo

$$
d = \sqrt{2(1 - \rho)},
$$

donde ρ es la correlación. Dos neuronas perfectamente correlacionadas quedan a distancia 0; dos sin correlación, a distancia √2; dos con actividad opuesta, a distancia 2. Esta fórmula no es arbitraria: si normalizas la actividad de cada neurona para que tenga media 0 y longitud 1, es exactamente la distancia euclidiana entre esos vectores.

Otra decisión importante es si la distancia debe medirse en línea recta o a lo largo de los datos. En una nube con forma de espiral, dos puntos de vueltas vecinas pueden estar cerca en línea recta pero lejos si hay que recorrer la espiral para ir de uno a otro. La **distancia geodésica** aproximada se calcula con el grafo de vecinos cercanos: unes cada punto con sus vecinos más próximos y mides la distancia como el camino más corto en ese grafo, con el algoritmo de Dijkstra. Con esa distancia, el complejo de Vietoris–Rips "sigue" la espiral en lugar de atravesarla. Y, como explica el comentario de la lectura, si solo te interesa la forma y no las escalas exactas, cualquier transformación creciente de las distancias da la misma familia de complejos.

## 10. Muestreo: ¿cuándo la nube ve la forma verdadera?

La pregunta 3 de la lectura tiene una respuesta matemática. Supón que los puntos son una muestra de una forma continua M, por ejemplo un círculo, y que la muestra es **densa**: todo punto de M está a menos de δ de algún punto de la muestra. ¿Recupera el complejo la forma de M?

Hay dos resultados clásicos. En 1995, Jean-Claude Hausmann demostró que, para una variedad compacta con su distancia intrínseca, el complejo de Vietoris–Rips de la variedad entera a una escala suficientemente pequeña tiene la misma forma que la variedad. En 2008, Partha Niyogi, Stephen Smale y Shmuel Weinberger probaron una versión para muestras finitas: si la muestra es lo bastante densa en relación con la curvatura de M, y se eligen bien el radio de las bolas y la cantidad de puntos, la unión de bolas tiene la misma homología que M con una probabilidad tan alta como se quiera.

El ejercicio 10 muestra lo que pasa con un ejemplo concreto: doce puntos repartidos en un círculo. A escalas pequeñas no se ve nada, a escalas medias se ve el círculo correctamente, y a escalas grandes aparecen formas que el círculo no tiene, como en el hexágono. La forma verdadera solo se ve en una ventana de escalas, y la ventana es más ancha cuanto más densa es la muestra. Esa es la razón práctica de mirar todas las escalas a la vez: en datos reales no sabemos de antemano dónde está la ventana.

## 11. Complejos más económicos

La sección 5 mostró que Vietoris–Rips crece de manera explosiva. Hay dos maneras clásicas de construir complejos más pequeños que conservan la forma.

El **complejo alfa**, propuesto por Herbert Edelsbrunner y sus colaboradores en la década de 1980, usa la triangulación de Delaunay: entre todas las maneras de triangular una nube de puntos en el plano, la de Delaunay es la que evita los triángulos muy alargados, y en el espacio de d dimensiones tiene un número de símplices mucho menor que todos los subconjuntos posibles. El complejo alfa toma, a cada radio r, solo los símplices de Delaunay cuyas bolas de radio r se tocan. Por el teorema del nervio tiene la misma forma que la unión de bolas, igual que el de Čech, pero es mucho más pequeño. Su limitación es que necesita coordenadas y funciona bien solo en dimensiones bajas, como dos o tres.

El **complejo testigo**, propuesto por Vin de Silva y Gunnar Carlsson en 2004, elige unos pocos puntos de referencia,, que en inglés se llaman "landmarks", y usa el resto de la nube solo como testigo de qué grupos de referencias están cerca. Con cien puntos de referencia en lugar de diez mil puntos, el complejo es manejable, y si las referencias están bien repartidas, por ejemplo eligiendo cada nueva referencia lo más lejos posible de las anteriores, la forma se conserva bastante bien. Es una de las técnicas que permiten aplicar la homología persistente a conjuntos de datos de millones de puntos.

## 12. Ejercicios
1. Tres puntos forman un triángulo equilátero de lado 2. ¿Cuál es VR(ε) para ε = 1, 2 y 3? ¿Cuándo aparece un agujero?
2. Cinco puntos en los vértices de un pentágono regular de lado 1 tienen diagonales de longitud 1.618. ¿Qué números de Betti tiene VR(ε) para ε = 1.2 y para ε = 1.7?
3. Si una nube tiene 100 puntos y todos están unidos, ¿cuántos triángulos tiene el complejo?
4. Con el código, calcula VR(ε) del hexágono con ε = 1.75 pero con `dim_max=2`. ¿Cambia el resultado? ¿Por qué?
5. Toma ocho puntos en los vértices de un octágono regular de radio 1 y prueba las escalas 0.8, 1.5 y 1.9. Describe lo que ves.
6. ¿Por qué el complejo de Vietoris–Rips solo necesita la matriz de distancias? Da un ejemplo de datos sin coordenadas en los que se podría usar.
7. Tres puntos forman un triángulo equilátero de lado 2, como en el ejercicio 1. El centro del triángulo está a distancia 2/√3 ≈ 1.155 de cada vértice. ¿Qué es el complejo de Čech con radio r = 1? ¿Y VR(2)? ¿A partir de qué radio el complejo de Čech rellena el triángulo?
8. Para los cuatro vértices del cuadrado de lado 1 de la sección 3, ¿con qué radio r aparecen las aristas del complejo de Čech? ¿Con qué radio se rellena el cuadrado? Compara con las escalas de VR de la tabla.
9. Usa la fórmula d = √(2(1 − ρ)) para convertir en distancias las correlaciones 0.5, 0 y −0.5. ¿Qué correlación corresponde a la distancia 1?
10. Toma doce puntos repartidos de manera uniforme en un círculo de radio 1. La distancia entre vecinos es 2 sen(π/12) ≈ 0.518, la siguiente es 1, la siguiente 1.414 y la siguiente 1.732. Con el código, calcula los números de Betti con `dim_max=3` para ε = 0.52, 1.01, 1.42 y 1.74. ¿En qué ventana de escalas se ve el círculo?

## 13. Respuestas razonadas
1. Con ε = 1, tres puntos sueltos. Con ε = 2 están las tres aristas y también el triángulo, porque las tres distancias son menores o iguales que 2. Con ε = 3 es lo mismo. Nunca aparece un agujero: en Vietoris–Rips, un triángulo se rellena en cuanto están sus tres aristas.
2. Con ε = 1.2, solo los lados: un círculo, [1, 1]. Con ε = 1.7 están todas las aristas y todos los triángulos posibles, así que es un símplice lleno: [1, 0, 0].
3. C(100, 3) = 161 700 triángulos.
4. No cambia, porque el octaedro no tiene tetraedros que cortar: con 1.75 no hay grupos de cuatro puntos unidos de dos en dos.
5. El lado mide 0.765, la siguiente distancia 1.414 y la siguiente 1.848. Con 0.8 se ve un círculo, [1, 1]. Con 1.5 cada punto se une a los dos siguientes y el resultado sigue teniendo un agujero, [1, 1]. Con 1.9 cada punto se une a todos menos a su opuesto, como en el hexágono, pero ahora hay 16 tetraedros y ningún símplice de dimensión 4. Con `dim_max=5`, el código da [1, 0, 0, 1]: una esfera de tres dimensiones, una cavidad un nivel más arriba que la del hexágono.
6. Porque un símplice se decide con las distancias de dos en dos. Sirve, por ejemplo, para neuronas, si la "distancia" entre dos neuronas es qué tan distinta es su actividad, o para documentos, con una medida de qué tan distintos son sus textos.
7. Con r = 1, las bolas se tocan de dos en dos, porque los vértices están a distancia 2, pero las tres no tienen ningún punto común: el punto más cercano a los tres vértices es el centro, y está a 1.155. El complejo de Čech es el borde del triángulo, con un agujero, [1, 1]. En cambio, VR(2) rellena el triángulo, porque las tres distancias son menores o iguales que 2: [1, 0]. El complejo de Čech se rellena a partir de r = 2/√3 ≈ 1.155. Es la diferencia entre las dos construcciones: Vietoris–Rips rellena en cuanto las aristas están, Čech espera a que las bolas tengan un punto común.
8. Las aristas aparecen cuando las bolas de los vértices vecinos se tocan, con r = 0.5, porque los vecinos están a distancia 1. El cuadrado se rellena cuando las cuatro bolas se tocan en el centro, que está a √2/2 ≈ 0.707 de cada vértice. En VR las escalas son 1 y 1.414, el doble exacto. En este ejemplo VR(2r) y Č(r) coinciden para todo r, así que las dos inclusiones de la sección 8 son igualdades.
9. Con ρ = 0.5, d = √1 = 1. Con ρ = 0, d = √2 ≈ 1.414. Con ρ = −0.5, d = √3 ≈ 1.732. La distancia 1 corresponde a ρ = 0.5.
10. El código da [1, 1] con 0.52, porque ya aparecen las aristas entre vecinos; [1, 1, 0] con 1.01; [1, 1, 0] con 1.42, y [1, 0, 3] con 1.74. El círculo se ve para ε entre 0.518 y 1.732, una ventana ancha. Con 1.74, cada punto está unido a todos menos a los tres más lejanos, y el complejo forma tres cavidades de dimensión 2, como la esfera del hexágono pero triplicada. Es un caso del resultado de Adamaszek y Adams que cita la sección de investigación: si cada punto se une con sus k vecinos más cercanos a cada lado, y k es la tercera parte de n, aparecen n − 2k − 1 esferas huecas. Aquí n = 12 y k = 4, así que aparecen 12 − 8 − 1 = 3.

## 14. Conexión con la investigación
El complejo de Vietoris–Rips es la construcción más usada en el análisis topológico de datos porque solo pide una matriz de distancias. Esa ventaja es central en neurociencia: Giusti, Pastalkova, Curto e Itskov usaron en 2015 la matriz de correlaciones entre neuronas del hipocampo, sin ninguna coordenada, y construyeron con ella complejos de cliques, que son la misma idea que Vietoris–Rips, para detectar estructura geométrica en la actividad. El ejemplo del hexágono no es una rareza: Adamaszek y Adams calcularon en 2017 la forma exacta de los complejos de Vietoris–Rips de puntos sobre un círculo y mostraron que, según la escala, aparecen esferas de dimensiones cada vez mayores.

La pregunta de Riemann sobre lo discreto y lo continuo sigue viva en este campo. Cuando una población de neuronas codifica una variable continua, como la dirección de la cabeza o la posición en un cuarto, lo que se registra es una lista finita de patrones de actividad, uno por instante. Reconstruir, a partir de esa lista, el círculo o el toro en el que vive la variable es exactamente el paso de una variedad discreta a una continua, y la ventana de escalas del ejercicio 10 es lo que decide si la reconstrucción es creíble. Los métodos que estiman esa ventana a partir de los datos, con submuestreo y pruebas estadísticas, son un área de investigación activa.

## Recursos para profundizar

**Texto completo de la lectura (gratuito, dominio público)**

- [Riemann, "Ueber die Hypothesen, welche der Geometrie zu Grunde liegen" (1854), transcripción de Paolo Caressa](https://www.caressa.it/pdf/riemann01.pdf) — el texto alemán completo de la conferencia, en catorce páginas.

**Gratuitos**

- [Ghrist, *Elementary Applied Topology* (capítulos en PDF)](https://www2.math.upenn.edu/~ghrist/notes.html) — presenta los complejos de Vietoris–Rips y de Čech con ejemplos aplicados (inglés).
- [Otter, Porter, Tillmann, Grindrod y Harrington, *A roadmap for the computation of persistent homology*](https://arxiv.org/abs/1506.08903) — guía práctica que explica cómo se construyen estos complejos y cómo los calculan los programas actuales (inglés).

**Libro comercial opcional**

- [Edelsbrunner y Harer, *Computational Topology: An Introduction*](https://bookstore.ams.org/mbk-69) — el capítulo III trata los complejos que se construyen a partir de puntos (inglés).
