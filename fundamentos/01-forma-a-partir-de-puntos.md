---
title: "01 · Forma a partir de puntos"
layout: default
nav_order: 1
permalink: /fundamentos/forma-a-partir-de-puntos/
parent: "01 · Fundamentos"
---
# 01 · Forma a partir de puntos: distancia, escala y componentes

**Duración sugerida:** 3 a 4 horas, repartidas en dos sesiones. La primera puede cubrir las secciones 1 a 6 y la segunda la lectura y las secciones 8 a 11.

**Requisitos previos:** distancia entre dos puntos del plano; Python básico.

**Herramientas:** papel cuadriculado y calculadora; Python opcional.

## Cómo leer esta clase

Las secciones 1 a 6 presentan la idea central del curso: mirar una nube de puntos a todas las escalas y contar cuántas piezas tiene. Haz a mano la tabla de la sección 4 antes de correr el programa de la sección 6. La sección 7 es una lectura del artículo de Leonhard Euler sobre los puentes de Königsberg, de 1736, que suele contarse como el nacimiento de la topología y de la teoría de grafos. Las secciones 8 a 11 sacan de esa lectura las herramientas que el resto del curso necesita: el grado de un vértice y la cuenta de Euler, el árbol de expansión mínima que se esconde detrás de las fusiones, lo que significa que un rasgo sea un invariante, y una primera manera de leer la lista de fusiones para encontrar grupos. Al final hay diez ejercicios con respuestas razonadas.

## Qué aprenderás

- Explicar qué rasgos de una forma le interesan a la topología y cuáles ignora.
- Representar datos como una nube de puntos con una distancia.
- Agrupar los puntos a una escala ε y contar sus componentes conexas.
- Encontrar las escalas en las que dos grupos se unen.
- Explicar por qué no existe una escala correcta y por qué eso lleva a la idea de persistencia.
- Leer el argumento de Euler sobre los puentes de Königsberg y reconocer en él la primera prueba de que un problema depende solo de cómo están conectadas las cosas.
- Calcular el grado de cada vértice de un grafo y usar la cuenta de Euler para decidir si existe un recorrido que pase una sola vez por cada arista.
- Relacionar la lista de fusiones con el árbol de expansión mínima y con el agrupamiento jerárquico de enlace simple.
- Explicar qué es un invariante topológico y por qué el número de componentes lo es.
- Usar el salto más grande de la lista de fusiones como primera pista para elegir cuántos grupos tiene una nube, y reconocer cuándo esa pista falla.

## 1. Intuición: lo que la topología mira

La geometría mide longitudes, ángulos y áreas. La topología se queda con lo que sobrevive cuando estiras o doblas una figura sin romperla ni pegarla: **cuántas piezas** tiene, **cuántos agujeros** encierra y **cuántas cavidades** tiene por dentro.

Con esa mirada, un círculo y un cuadrado son la misma forma: los dos son una sola pieza con un agujero. Una taza con asa y una dona también: una pieza, un agujero que la atraviesa. En cambio, un círculo y un disco lleno son distintos, porque el disco no tiene agujero.

Esto importa para los datos porque las mediciones reales tienen ruido. Si una nube de puntos traza un anillo, la posición exacta de cada punto cambia de un experimento a otro, pero el anillo sigue ahí. La topología busca justamente esos rasgos que no dependen de los detalles.

La palabra viene del griego "topos", lugar, y la puso en circulación Johann Benedict Listing con un libro de 1847, *Vorstudien zur Topologie*. Antes se hablaba de "analysis situs" o geometría de la posición, un nombre que propuso Gottfried Leibniz en el siglo XVII para una geometría que no midiera nada y solo se fijara en cómo están situadas las cosas unas respecto de otras. Leibniz nunca llegó a construir esa geometría. El primer problema que se resolvió con ese espíritu fue el de los siete puentes de Königsberg, y es la lectura de esta clase. Lo notable de la solución de Euler es lo que deja fuera: la longitud de los puentes, la forma de la isla y la anchura del río no importan. Solo importa qué orilla está conectada con cuál, y por cuántos puentes. Esa misma manera de olvidar los detalles es la que este curso aplica a los datos.

## 2. Datos como nube de puntos

Una **nube de puntos** es una lista de puntos con una forma de medir la distancia entre ellos. En el plano usamos la distancia euclidiana:

$$
d(p, q) = \sqrt{(p_1 - q_1)^2 + (p_2 - q_2)^2}
$$

La misma fórmula funciona en cualquier número de dimensiones: un punto puede ser la actividad de cien neuronas en un instante, o los píxeles de una imagen. Todo lo que haremos usa solo las distancias, así que no importa cuántas coordenadas tenga cada punto.

## 3. Unir los puntos a una escala

Una nube de puntos, tomada al pie de la letra, son puntos sueltos sin forma. Para ver una forma hay que decidir qué puntos están "cerca". Elegimos una escala ε (épsilon) y unimos con una arista cada par de puntos a distancia menor o igual que ε:

$$
p \sim q \iff d(p, q) \le \varepsilon
$$

Así obtenemos un **grafo**. Dos puntos quedan en la misma **componente conexa** si puedes ir de uno a otro saltando por aristas, aunque no estén unidos directamente. El número de componentes conexas es el primer rasgo topológico que vamos a medir: cuántas piezas tiene la nube a esa escala.

Fíjate en la diferencia entre estar unidos directamente y estar en la misma componente. Con ε = 1, los puntos (0, 0) y (1, 1) del ejemplo siguiente no tienen arista entre ellos, porque están a distancia √2, pero sí están en la misma componente, porque puedes ir de uno a otro pasando por (1, 0). La relación "estar en la misma componente" es más débil que "estar cerca", y tiene una propiedad que la cercanía no tiene: si p está en la misma componente que q, y q en la misma que r, entonces p está en la misma que r. Por eso las componentes reparten la nube en grupos sin solaparse, y por eso se pueden contar.

## 4. Ejemplo a mano

Toma estos ocho puntos:

| Grupo | Puntos |
|---|---|
| Racimo A | (0, 0), (1, 0), (0, 1), (1, 1) |
| Racimo B | (5, 5), (6, 5), (5, 6) |
| Punto suelto C | (10, 0) |

Dentro de cada racimo, los vecinos están a distancia 1 y las diagonales a √2 ≈ 1.41. Las distancias más cortas entre grupos son estas:

- De A a B: entre (1, 1) y (5, 5), √32 ≈ 5.66.
- De B a C: entre (6, 5) y (10, 0), √41 ≈ 6.40.
- De A a C: entre (1, 0) y (10, 0), 9.

Ahora cuenta las piezas a varias escalas:

| ε | Componentes | Qué pasa |
|---|---|---|
| 0.5 | 8 | Ninguna arista: cada punto está solo. |
| 1.0 | 3 | Cada racimo se une por sus lados. |
| 1.5 | 3 | Aparecen las diagonales, pero no cambia nada. |
| 6.0 | 2 | A y B se unieron a 5.66; C sigue aparte. |
| 7.5 | 1 | C se une a B a 6.40. |

El número de piezas solo cambia en tres escalas: 1, 5.66 y 6.40. Entre esos valores, mover ε no cambia la respuesta.

## 5. No hay una escala correcta

¿Cuántas piezas tiene esta nube? Depende de a quién le preguntes:

- Con ε pequeño, ocho: solo ves ruido.
- Con ε entre 1 y 5.66, tres: los dos racimos y el punto suelto.
- Con ε grande, una: todo se ve como una mancha.

Elegir un solo ε es arbitrario. La idea central de la topología computacional es **no elegir**: mirar todas las escalas a la vez y anotar en qué escala nace y en qué escala muere cada rasgo. Un rasgo que sobrevive en un intervalo largo de escalas, como los tres grupos entre 1 y 5.66, probablemente es real. Uno que dura poco probablemente es ruido. A esto se le llama **persistencia**, y será el tema del módulo 02.

Por ahora, la lista de escalas en las que dos grupos se unen ya es un primer resumen de la forma: para nuestra nube es 1, 1, 1, 1, 1, 5.66, 6.40. Cinco uniones tempranas dentro de los racimos y dos tardías entre grupos.

Esta lista tiene una virtud importante: no depende de ninguna elección. No hubo que fijar un ε, ni decir de antemano cuántos grupos esperamos. Es un resumen de la nube a todas las escalas a la vez, y cualquier respuesta a la pregunta "¿cuántas piezas hay con ε fijo?" se puede leer en ella: con ε fijo, el número de piezas es n menos el número de fusiones que valen ε o menos. Con ε = 6, por ejemplo, hay seis fusiones de 6 o menos, y quedan 8 − 6 = 2 piezas, como en la tabla.

## 6. Ejemplo en Python sin dependencias

`componentes` agrupa los puntos con una estructura llamada **unión–búsqueda**: cada punto apunta a un representante de su grupo, y unir dos grupos es hacer que un representante apunte al otro. `fusiones` recorre los pares del más cercano al más lejano y anota la distancia cada vez que une dos grupos distintos.

```python
import math

def distancia(p, q):
    return math.sqrt(sum((a - b) ** 2 for a, b in zip(p, q)))

def componentes(puntos, eps):
    """Grupos de puntos que se pueden unir con saltos de longitud <= eps."""
    padre = list(range(len(puntos)))

    def raiz(i):
        while padre[i] != i:
            padre[i] = padre[padre[i]]
            i = padre[i]
        return i

    for i in range(len(puntos)):
        for j in range(i + 1, len(puntos)):
            if distancia(puntos[i], puntos[j]) <= eps:
                padre[raiz(i)] = raiz(j)
    grupos = {}
    for i in range(len(puntos)):
        grupos.setdefault(raiz(i), []).append(i)
    return list(grupos.values())

def fusiones(puntos):
    """Escalas en las que dos grupos se unen, de menor a mayor."""
    pares = sorted((distancia(puntos[i], puntos[j]), i, j)
                   for i in range(len(puntos))
                   for j in range(i + 1, len(puntos)))
    padre = list(range(len(puntos)))

    def raiz(i):
        while padre[i] != i:
            i = padre[i]
        return i

    eventos = []
    for d, i, j in pares:
        ri, rj = raiz(i), raiz(j)
        if ri != rj:
            padre[ri] = rj
            eventos.append(round(d, 3))
    return eventos

puntos = [(0, 0), (1, 0), (0, 1), (1, 1),   # racimo A
          (5, 5), (6, 5), (5, 6),           # racimo B
          (10, 0)]                          # punto suelto C

for eps in (0.5, 1.0, 1.5, 6.0, 7.5):
    print(eps, len(componentes(puntos, eps)))
# 0.5 8
# 1.0 3
# 1.5 3
# 6.0 2
# 7.5 1

print(componentes(puntos, 6.0))  # [[0, 1, 2, 3, 4, 5, 6], [7]]
print(fusiones(puntos))          # [1.0, 1.0, 1.0, 1.0, 1.0, 5.657, 6.403]
```

Con n puntos siempre hay exactamente n − 1 fusiones, porque cada una reduce en uno el número de grupos hasta que queda uno solo. Si conoces el algoritmo de Kruskal para árboles de expansión mínima, `fusiones` es ese mismo algoritmo: las fusiones son las longitudes de las aristas del árbol.

## 7. Lectura: Euler y los puentes de Königsberg

**Contexto.** Leonhard Euler (1707–1783) tenía veintiocho años y trabajaba en la Academia de Ciencias de San Petersburgo cuando presentó, en 1735, una memoria sobre un acertijo que circulaba en Königsberg, la ciudad prusiana que hoy es Kaliningrado, en Rusia. El río Pregel rodeaba la isla del Kneiphof y se partía en dos brazos, y siete puentes unían las cuatro zonas de tierra. La pregunta era si se podía dar un paseo que cruzara cada puente exactamente una vez. Euler no se conformó con responder que no: buscó una regla que sirviera para cualquier río y cualquier número de puentes. El artículo se publicó en 1741, en el volumen de los *Commentarii* de la Academia correspondiente a 1736, y es el texto que suele citarse como el primero de la teoría de grafos y de la topología.

> §1. Además de la parte de la geometría que trata de las cantidades, y que se ha cultivado en todo tiempo con el mayor empeño, Leibniz mencionó por primera vez otra parte, todavía muy poco conocida, a la que llamó geometría de la posición. Según él, esta parte se ocupa solo de determinar la posición y de averiguar las propiedades de la posición; en ella no hay que atender a las cantidades ni usar el cálculo de las cantidades. Pero qué clase de problemas pertenecen a esta geometría de la posición, y qué método conviene usar para resolverlos, no está suficientemente definido. Por eso, cuando hace poco se mencionó cierto problema que parecía pertenecer a la geometría, pero que estaba planteado de tal modo que no pedía determinar cantidades ni admitía una solución con ayuda del cálculo de cantidades, no dudé en referirlo a la geometría de la posición, sobre todo porque en su solución solo entra en consideración la posición, y el cálculo no sirve en absoluto. Decidí, entonces, exponer aquí el método que encontré para resolver problemas de este tipo, como una muestra de la geometría de la posición.
>
> §2. El problema, que según me dijeron es bastante conocido, era el siguiente. En Königsberg, en Prusia, hay una isla A llamada el Kneiphof, y el río que la rodea se divide en dos brazos, como se ve en la figura; los brazos de este río están provistos de siete puentes, a, b, c, d, e, f y g. Sobre estos puentes se planteaba la pregunta de si alguien puede organizar su paseo de manera que pase por cada puente una vez y no más de una vez. Me dijeron que unos niegan que se pueda hacer y otros lo dudan, pero que nadie lo afirma. A partir de esto me formulé el siguiente problema, muy general: cualquiera que sea la forma del río y su división en brazos, y cualquiera que sea el número de puentes, encontrar si se puede pasar por cada puente una sola vez o no.
>
> §3. En lo que toca al problema de Königsberg de los siete puentes, se podría resolver haciendo una enumeración completa de todos los paseos posibles; de ellos se sabría si alguno cumple la condición o ninguno. Pero este modo de resolverlo sería demasiado difícil y laborioso por el gran número de combinaciones, y en otras preguntas con muchos más puentes ni siquiera se podría usar. Además, si se lleva la operación hasta el final, se encuentran muchas cosas que no estaban en la pregunta, y en eso consiste sin duda la causa de tanta dificultad. Por eso, dejando de lado este método, busqué otro que no diera más de lo que muestra si tal paseo se puede organizar o no; sospechaba que un método así sería mucho más simple.
>
> §4. Todo mi método se apoya en una manera adecuada de designar cada paso por un puente. Uso para ello las letras mayúsculas A, B, C, D, asignadas a cada una de las regiones que el río separa. Así, si alguien pasa de la región A a la región B por el puente a o por el b, designo ese paso con las letras AB, de las cuales la primera indica la región de la que salió el caminante, y la segunda la región a la que llegó después de cruzar el puente.
>
> […]
>
> §20. Así pues, en cualquier caso que se proponga, se podrá reconocer en seguida y con toda facilidad, con ayuda de esta regla, si se puede organizar un paso por todos los puentes una sola vez o no. Si hay más de dos regiones a las que llega un número impar de puentes, se puede afirmar con certeza que tal paso no existe. Si en cambio el número de puentes que llegan es impar solo en dos regiones, el paso se podrá hacer con tal de que el paseo empiece en una de esas dos regiones. Si, finalmente, no hay ninguna región a la que lleguen puentes en número impar, el paso deseado se podrá hacer empiece donde empiece el paseo. Con esta regla, pues, el problema propuesto queda resuelto por completo.
>
> — Leonhard Euler, "Solutio problematis ad geometriam situs pertinentis", *Commentarii academiae scientiarum Petropolitanae* 8 (1736, publicado en 1741), pp. 128–130 y 139 (traducción propia desde el latín)

**Preguntas guía.**

1. Euler dice que en su problema "solo entra en consideración la posición". ¿Qué datos del mapa de Königsberg descarta, y cuáles conserva?
2. En el §3 rechaza enumerar todos los paseos, y no solo porque sean muchos: dice que ese método "encuentra muchas cosas que no estaban en la pregunta". ¿Qué quiere decir? ¿Qué es lo único que su método quiere saber?
3. En el §4, Euler reemplaza las regiones por letras y los cruces por pares de letras. ¿Qué parte de esa notación corresponde a los vértices de un grafo y qué parte a las aristas?
4. A la isla A llegan cinco puentes, y a cada una de las otras tres regiones llegan tres. Con la regla del §20, ¿qué concluyes?
5. Compara la estrategia de Euler con la de la sección 5 de esta clase. ¿En qué se parece buscar una regla que no dependa de la forma del río a buscar un resumen de la nube que no dependa de ε?

**Comentario.** El gesto de Euler es el mismo que este curso hace con los datos: quedarse con la estructura de conexiones y tirar todo lo demás. Un mapa de la ciudad tiene calles, distancias, la curva del río y el ancho de cada puente. Euler se queda con cuatro regiones y siete conexiones. Hoy diríamos que reemplazó el mapa por un grafo con cuatro vértices y siete aristas, aunque él no dibujó ese grafo: los dibujos de puntos y líneas llegaron más de un siglo después, y la palabra "grafo" la introdujo James Joseph Sylvester en 1878. Lo que sí hizo fue darse cuenta de que el problema solo dependía de esos datos.

La regla del §20 descansa en una observación sencilla. Cada vez que el paseo entra en una región por un puente, tiene que salir por otro, salvo en la región donde empieza y en la que termina. Entonces, en las regiones intermedias, los puentes se gastan de dos en dos, y su número tiene que ser par. Solo la región de salida y la de llegada pueden tener un número impar de puentes. En Königsberg las cuatro regiones tienen un número impar, cinco, tres, tres y tres, así que el paseo es imposible. Euler demostró con cuidado que la condición es necesaria. Que también basta, es decir, que cuando hay cero o dos regiones impares el paseo siempre existe, lo afirmó sin una prueba completa, y la primera demostración la publicó Carl Hierholzer en 1873.

Hay una lección más en el §3, y es la que más importa para la computación. Euler distingue entre un método que construye todas las soluciones y uno que solo responde si existe alguna. El segundo es mucho más barato, porque no hace más trabajo del que la pregunta pide. La homología, que verás en las clases siguientes, tiene el mismo espíritu: no te dice cómo es cada ciclo de un espacio, solo cuántos ciclos independientes hay, y por eso se puede calcular con álgebra lineal aunque los espacios sean enormes.

## 8. Grados y la cuenta de Euler

En un grafo, el **grado** de un vértice es el número de aristas que tocan ese vértice. En el grafo de Königsberg, el grado de la isla es 5 y el de cada una de las otras regiones es 3. Más adelante en el mismo artículo Euler hace una observación que hoy se llama el lema del apretón de manos: si sumas los grados de todos los vértices, obtienes el doble del número de aristas. La razón es que cada arista tiene dos extremos y por eso se cuenta dos veces, una en cada vértice que toca. En Königsberg, 5 + 3 + 3 + 3 = 14, que es el doble de los siete puentes.

De ahí sale una consecuencia inmediata: el número de vértices de grado impar siempre es par. La suma de los grados es par, y una suma de números da par solo si tiene una cantidad par de sumandos impares. Por eso la regla del §20 habla de "más de dos", "dos" o "ninguna" región impar, y nunca de una o de tres: esos casos no pueden ocurrir.

La regla de Euler, con la prueba de Hierholzer, se enuncia hoy así: un grafo conexo tiene un recorrido que pasa una sola vez por cada arista si y solo si tiene cero o dos vértices de grado impar. Si tiene cero, el recorrido puede empezar en cualquier vértice y termina donde empezó; si tiene dos, empieza en uno y termina en el otro. A ese recorrido se le llama camino euleriano, o ciclo euleriano cuando cierra. Fíjate en la palabra "conexo": si el grafo tiene dos componentes con aristas, ningún paseo puede recorrerlas todas, por más pares que sean los grados. El número de componentes, el rasgo de esta clase, es la primera condición que hay que revisar.

Para el grafo que construye la sección 3 a partir de una nube de puntos, el grado de un punto es cuántos vecinos tiene a distancia ε o menos. En la nube de la clase, con ε = 1, cada punto del racimo A tiene grado 2, porque toca a sus dos vecinos de lado; con ε = 1.5 tiene grado 3, porque se suma la diagonal. El grado es una medida local, que mira solo alrededor de cada punto. El número de componentes es una medida global, que depende de cómo se encadenan todas las aristas. La topología vive en las medidas globales.

## 9. Las fusiones son un árbol

El programa de la sección 6 recorre los pares de puntos del más cercano al más lejano y une dos grupos cada vez que encuentra un par que todavía no estaba conectado. Si en lugar de anotar solo la distancia anotas también la arista que causó la fusión, obtienes un conjunto de n − 1 aristas que conecta todos los puntos sin formar ningún ciclo: un **árbol**. Y entre todos los árboles que conectan los puntos, es el de menor longitud total. Por eso se le llama **árbol de expansión mínima**. En la nube de la clase, su longitud total es 5 × 1 + 5.66 + 6.40 ≈ 17.06.

Este árbol tiene una historia propia. Otakar Borůvka lo estudió en 1926 para planear una red eléctrica en Moravia que conectara todas las poblaciones con el menor cable posible. Joseph Kruskal publicó en 1956 el algoritmo de la sección 6, y Robert Prim otro en 1957 que hace crecer el árbol desde un solo punto. Que tres problemas tan distintos, el cableado, el agrupamiento y la topología de los datos, lleven al mismo objeto es una señal de que el objeto es natural.

En estadística, el mismo procedimiento se llama **agrupamiento jerárquico de enlace simple**. La lista de fusiones se dibuja como un **dendrograma**: un diagrama en forma de árbol genealógico en el que cada punto es una hoja, y dos ramas se unen a la altura de la distancia en la que sus grupos se fusionaron. Cortar el dendrograma a una altura ε da exactamente las componentes de la sección 3 con esa escala. La clase 02 del módulo de persistencia mostrará que el código de barras de dimensión 0 guarda la misma información que este dendrograma, ordenada de otra manera.

## 10. Qué es un invariante

En la sección 1 dijimos que la topología se queda con lo que sobrevive cuando estiras o doblas una figura sin romperla ni pegarla. La palabra técnica para esas deformaciones es **homeomorfismo**: una correspondencia uno a uno entre dos espacios que es continua en las dos direcciones, es decir, que manda puntos cercanos a puntos cercanos y cuya inversa también lo hace. Dos espacios son homeomorfos si existe un homeomorfismo entre ellos. Un círculo y un cuadrado lo son; un círculo y un segmento no, porque cortar el círculo para estirarlo en un segmento rompe la cercanía entre los dos extremos.

Un **invariante topológico** es un número, o cualquier otro dato, que vale lo mismo para dos espacios homeomorfos. El número de componentes conexas es el más sencillo. Un homeomorfismo no puede partir una pieza en dos, porque sería romper, ni juntar dos piezas en una, porque sería pegar. Por lo tanto dos espacios homeomorfos tienen el mismo número de piezas. La lógica sirve sobre todo en sentido contrario: si dos espacios tienen distinto número de piezas, no son homeomorfos, y no hace falta buscar más. Así se demuestra que algo es imposible sin probar todas las deformaciones posibles, igual que Euler demostró que el paseo era imposible sin probar todos los paseos.

Un ejemplo con letras, dibujadas con trazos delgados en una tipografía sencilla sin remates. La i minúscula tiene dos piezas, el cuerpo y el punto; la l tiene una. Por eso no son homeomorfas, aunque se parezcan. La O y la D tienen una pieza cada una y las dos encierran un agujero; son homeomorfas. La B tiene una pieza pero dos agujeros, así que no es homeomorfa a la O. Para separar la O de la B hace falta un invariante que cuente agujeros, y ese es el trabajo de la homología, que se construye en la clase 03.

Con los datos hay una sutileza. Una nube de puntos finita, como espacio, es solo un montón de puntos sueltos, y su número de componentes es siempre el número de puntos. Lo que medimos no es un invariante de la nube, sino de los grafos y complejos que construimos con ella a cada escala. Por eso el resultado no es un número sino una lista, la de fusiones, y la pregunta interesante no es cuántas piezas hay, sino cuánto dura cada respuesta cuando ε crece.

## 11. Leer la lista de fusiones

La lista de fusiones de la nube de la clase es 1, 1, 1, 1, 1, 5.66, 6.40. Hay un salto muy grande entre el quinto valor y el sexto: de 1 a 5.66. Ese salto dice que, para cualquier ε entre 1 y 5.66, el número de piezas es el mismo, tres. Una regla práctica muy usada es buscar el salto más grande de la lista y cortar justo debajo del valor que está después del salto: el número de grupos que quedan es la respuesta más estable. En este caso el salto más grande da tres grupos, que son los dos racimos y el punto suelto.

La regla es solo una pista, y hay casos en que falla. El más conocido se llama **efecto cadena**. Toma dos racimos de cuatro puntos, uno con esquinas en (0, 0) y (1, 1) y otro con esquinas en (6, 0) y (7, 1), y une sus centros con una fila de cuatro puntos intermedios, en (2, 0.5), (3, 0.5), (4, 0.5) y (5, 0.5). A simple vista hay dos grupos con un puente delgado entre ellos. Pero la lista de fusiones termina en 1, 1, 1.12, 1.12: los puntos del puente están a distancia 1 entre sí y a 1.12 de cada racimo, y la nube se convierte en una sola pieza a la escala 1.12, sin ningún salto que separe los dos racimos. Sin el puente, la lista de los ocho puntos de los racimos sería 1, 1, 1, 1, 1, 1, 5, con un salto clarísimo. Unos pocos puntos bastan para encadenar dos grupos que parecen claramente separados.

El efecto cadena no es un error del algoritmo: dice algo verdadero sobre la nube, que los dos racimos están conectados por una fila de puntos cercanos. Pero muestra que contar componentes es un instrumento tosco. Las clases siguientes agregan dos cosas que lo afinan. La primera es mirar agujeros además de piezas, con triángulos y homología. La segunda, en el módulo de persistencia, es tratar la lista de fusiones como un código de barras y aprender a distinguir las barras largas de las cortas con más cuidado que el de una regla del salto.

## 12. Ejercicios
1. Calcula a mano la distancia entre (5, 6) y (10, 0). ¿Es menor que 6.40?
2. Para los puntos (0, 0), (2, 0), (4, 0), (10, 0) y (11, 0), ¿cuántas componentes hay con ε = 1, 2, 5 y 6?
3. ¿Cuál es la lista de fusiones de los puntos del ejercicio 2? ¿En qué intervalo de escalas se ven exactamente dos grupos?
4. Agrega el punto (8, 2) a la nube de la clase. Sin programar, ¿qué fusión tardía cambia y por qué?
5. Toma los seis vértices de un hexágono regular de lado 1. ¿Cuál es su lista de fusiones? ¿Qué rasgo obvio de esa forma no aparece en ella?
6. Modifica el código para usar la distancia de Manhattan, que suma cuánto difieren las coordenadas, cada diferencia sin signo: de (1, 1) a (4, 3) es 3 + 2 = 5. ¿Cambia la lista de fusiones de la nube de la clase?
7. A la isla del Kneiphof llegan cinco puentes y a cada una de las otras tres regiones llegan tres. Si se construyera un octavo puente entre las regiones B y C, ¿existiría el paseo? ¿Dónde tendría que empezar?
8. ¿Puede existir un grafo con siete vértices, todos de grado 3? Justifica tu respuesta con la cuenta de Euler.
9. Dibuja el árbol de expansión mínima de los ocho puntos de la clase. ¿Cuál es su longitud total? ¿Es único?
10. Calcula la lista de fusiones de los puntos (0, 0), (1, 0), (2, 0), (3, 0), (10, 0) y (20, 0). Aplica la regla del salto más grande. ¿Cuántos grupos sugiere? ¿Te parece una buena respuesta?

## 13. Respuestas razonadas
1. √((10 − 5)² + (0 − 6)²) = √61 ≈ 7.81. Es mayor que 6.40, así que no es la distancia más corta entre B y C.
2. Con ε = 1: (10, 0) y (11, 0) se unen; hay 4 componentes. Con ε = 2: los tres primeros puntos se unen; hay 2. Con ε = 5: siguen 2. Con ε = 6: (4, 0) alcanza a (10, 0); hay 1.
3. 1, 2, 2, 6. Hay exactamente dos grupos para ε entre 2 y 6 (sin incluir el 6), un intervalo largo: es el rasgo más claro de esa nube.
4. (8, 2) queda a √8 ≈ 2.83 de (10, 0) y a √13 ≈ 3.61 de (6, 5). Primero se une a C, y luego ese par se une a B: la lista termina en 2.83, 3.61 y 5.66. Ahora la fusión de C con el resto ocurre a 3.61 en lugar de 6.40, y es anterior a la de A con B. El punto nuevo hace de puente y C deja de verse aislado.
5. Las cinco fusiones valen 1: todos los vecinos del hexágono están a distancia 1. La lista no muestra el **agujero** del centro, aunque es lo más visible de la figura. Contar componentes solo mide piezas; para ver agujeros necesitamos triángulos y homología, que son las dos clases siguientes.
6. Dentro de los racimos las fusiones siguen valiendo 1, porque los vecinos difieren en una sola coordenada. Las tardías cambian: de A a B, de (1, 1) a (5, 5), 4 + 4 = 8; de B a C, de (6, 5) a (10, 0), 4 + 5 = 9, y de A a C, de (1, 0) a (10, 0), también 9. La lista queda 1, 1, 1, 1, 1, 8, 9. El número de grupos y su orden de unión no cambian; las escalas sí. La topología que veas depende de la distancia que elijas.
7. Con el puente nuevo, B y C pasan a tener cuatro puentes cada una, un número par, y quedan solo dos regiones impares: la isla A, con cinco, y D, con tres. Por la regla del §20 el paseo existe, y tiene que empezar en A o en D y terminar en la otra.
8. No. La suma de los grados sería 7 × 3 = 21, un número impar, pero la cuenta de Euler dice que la suma de los grados siempre es el doble del número de aristas, y por lo tanto par. Dicho de otra forma, un grafo no puede tener un número impar de vértices de grado impar.
9. El árbol usa cinco aristas de longitud 1 dentro de los racimos, la arista de (1, 1) a (5, 5) y la de (6, 5) a (10, 0). Su longitud total es 5 + √32 + √41 ≈ 17.06. No es único: dentro del racimo A hay cuatro aristas de longitud 1 que forman un cuadrado, y cualquiera tres de ellas sirven. Lo que sí es único es la lista de longitudes, que es la lista de fusiones. Esta diferencia importa: el árbol depende de cómo se desempaten las distancias iguales, la lista no, y por eso la lista es el resumen que usa la topología.
10. Las fusiones son 1, 1, 1, 7 y 10: los cuatro primeros puntos se unen a distancia 1, (10, 0) se une a ellos a distancia 7 y (20, 0) se une a todo a distancia 10. Los saltos de la lista son 0, 0, 6 y 3, y el más grande está entre 1 y 7, así que la regla sugiere cortar justo debajo de 7 y ver tres grupos: la fila de cuatro puntos y dos puntos sueltos. Es una respuesta razonable, pero hay que notar que los dos "grupos" de la derecha tienen un solo punto cada uno, y un punto solo puede ser un dato atípico más que un grupo. La regla del salto no distingue entre un grupo y un punto aislado, y esa es otra razón para mirar también cuántos puntos tiene cada pieza.

## 14. Conexión con la investigación
El conteo de componentes a todas las escalas es exactamente la **homología persistente de dimensión 0**, el primer resultado que calculan herramientas como Ripser o GUDHI, y coincide con el agrupamiento jerárquico de enlace simple que se usa en estadística. En neurociencia, la misma pregunta aparece al analizar la actividad de muchas neuronas: cada instante es un punto en un espacio de cientos de dimensiones, y ver si esos puntos forman grupos, un anillo o un toro dice qué variable codifica la población. La próxima clase da el paso que falta para ver agujeros: rellenar el espacio entre los puntos con triángulos.

El problema de Euler tiene descendientes muy activos. Los caminos eulerianos son la base de los algoritmos que ensamblan genomas a partir de millones de fragmentos cortos de ADN: cada fragmento se convierte en una arista de un grafo de De Bruijn, y la secuencia completa es un camino que pasa una vez por cada arista, idea que Pavel Pevzner y sus colaboradores popularizaron en 2001. El problema parecido de pasar una vez por cada vértice, y no por cada arista, se llama problema del camino hamiltoniano, y a diferencia del de Euler no tiene una regla sencilla: es uno de los problemas NP-completos clásicos. La diferencia entre los dos muestra lo que Euler intuyó en su §3: a veces una pregunta tiene una respuesta barata, y descubrirlo cambia todo.

## Recursos para profundizar

**Texto completo de la lectura (gratuito, dominio público)**

- [Euler, "Solutio problematis ad geometriam situs pertinentis" (1736), en el Euler Archive](https://scholarlycommons.pacific.edu/euler-works/53/) — facsímil del original en latín, con las figuras de los puentes.

**Gratuitos**

- [Ghrist, *Elementary Applied Topology* (capítulos en PDF)](https://www2.math.upenn.edu/~ghrist/notes.html) — un recorrido aplicado por complejos, homología y persistencia; el autor ofrece los capítulos en PDF para uso personal (inglés).
- [Hatcher, *Algebraic Topology*](https://pi.math.cornell.edu/~hatcher/AT/ATpage.html) — el texto clásico, libre en línea; para este curso basta el capítulo 0 sobre ideas geométricas (inglés).

**Libro comercial opcional**

- [Edelsbrunner y Harer, *Computational Topology: An Introduction*](https://bookstore.ams.org/mbk-69) — la referencia del área para algoritmos; el capítulo I trata grafos y el VII, la persistencia (inglés).
