---
title: "03 · Homología simplicial"
layout: default
nav_order: 3
permalink: /fundamentos/homologia-simplicial/
parent: "01 · Fundamentos"
---
# 03 · Homología simplicial: números de Betti con aritmética módulo 2

**Duración sugerida:** 3 a 4 horas, repartidas en dos sesiones. La primera puede cubrir las secciones 1 a 7 y la segunda la lectura y las secciones 9 a 11.

**Requisitos previos:** clases 01 y 02; rango de una matriz y eliminación gaussiana.

**Herramientas:** papel y calculadora; Python recomendado.

## Cómo leer esta clase

Las secciones 1 a 7 construyen la homología simplicial con aritmética módulo 2 y la calculan con rangos de matrices. Es la clase más técnica del módulo, así que conviene hacer a mano el ejemplo de la sección 5 antes de leer el código. La sección 8 es una lectura de Henri Poincaré, que en 1895 definió las homologías y los números de Betti en la memoria que fundó la topología algebraica. Las secciones 9 a 11 completan el cuadro: qué se pierde al trabajar módulo 2, cómo encontrar un ciclo concreto que rodee un agujero, y qué ve el grupo fundamental que la homología no ve. Al final hay diez ejercicios con respuestas razonadas.

## Qué aprenderás

- Sumar símplices con aritmética módulo 2 y escribir cadenas.
- Calcular el borde de una cadena y comprobar que el borde de un borde es cero.
- Distinguir ciclos de bordes y explicar por qué un agujero es un ciclo que no es borde.
- Calcular los números de Betti de un complejo con rangos de matrices de ceros y unos.
- Relacionar los números de Betti con la característica de Euler.
- Leer las definiciones de Poincaré y traducirlas al lenguaje de ciclos y bordes.
- Explicar qué es la torsión y por qué el plano proyectivo tiene números de Betti distintos con Z₂ y con los racionales.
- Distinguir entre el número de agujeros y un ciclo concreto que rodea uno de ellos.
- Explicar en qué se diferencia la homología del grupo fundamental y por qué los números de Betti no lo dicen todo.

## 1. Intuición: contar piezas, agujeros y cavidades por separado

La clase 02 terminó con un problema: un círculo y dos círculos tienen la misma χ. Queremos tres números en lugar de uno:

- b_0: cuántas **piezas** tiene la forma.
- b_1: cuántos **agujeros** tiene, como el de un anillo.
- b_2: cuántas **cavidades** encierra, como el interior hueco de una pelota.

Se llaman **números de Betti**. Un círculo tiene b_0 = 1 y b_1 = 1; dos círculos tienen b_0 = 2 y b_1 = 2. Ahora sí se distinguen.

¿Cómo detecta una computadora un agujero? Con esta idea: un agujero es un **camino cerrado que no rodea nada lleno**. El borde de un triángulo hueco es un camino cerrado que no se puede "rellenar" con triángulos del complejo. El borde de un triángulo lleno también es un camino cerrado, pero sí se rellena: es el borde del triángulo. La homología convierte esta idea en álgebra lineal.

El nombre "números de Betti" viene de Enrico Betti, un matemático italiano que en 1871 estudió los órdenes de conexión de los espacios de varias dimensiones, siguiendo una idea de Bernhard Riemann para las superficies. Poincaré los bautizó así en 1895, en la memoria que se lee en la sección 8. La palabra "homología", que Poincaré tomó del griego, quiere decir algo como "que concuerda": dos ciclos homólogos concuerdan en lo que dicen sobre la forma.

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

La fórmula ∂∂ = 0 tiene una lectura geométrica sencilla: el borde de algo no tiene borde. El borde de un disco es una circunferencia, y una circunferencia no tiene extremos. El borde de una bola es una esfera, y una esfera no tiene orilla. Todo el edificio de la homología se apoya en esta propiedad, porque es la que garantiza que los bordes estén dentro de los ciclos y que tenga sentido restar unos de otros.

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

Antes de seguir, vale la pena leer la fórmula de b₀. Como ∂₀ = 0, queda b₀ = n₀ − rango ∂₁. Cada arista que une dos piezas distintas aumenta el rango en uno y reduce en uno el número de piezas, y cada arista que cierra un ciclo no cambia el rango. Por eso b₀ es el número de componentes conexas de la clase 01, y el algoritmo de unión–búsqueda de esa clase es, en el fondo, una eliminación gaussiana de la matriz ∂₁ hecha con mucha astucia.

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

## 8. Lectura: Poincaré y el "Analysis situs"

**Contexto.** Henri Poincaré (1854–1912) publicó en 1895, en el *Journal de l'École polytechnique*, una memoria de ciento veinte páginas titulada simplemente "Analysis situs", el viejo nombre latino de la topología. En ella se propuso hacer para los espacios de cualquier dimensión lo que Riemann había hecho para las superficies: encontrar números que no cambien al deformarlos y que permitan distinguirlos. Ahí definió las homologías y los números de Betti, a los que llamó así en honor de Enrico Betti, que había estudiado ideas parecidas en 1871. También probó la generalización de la fórmula de Euler a todas las dimensiones, la fórmula de Euler–Poincaré de la sección 6, e introdujo el grupo fundamental, del que habla la sección 11. Es el texto fundador de la topología algebraica. La lectura reúne dos pasajes de la introducción, donde Poincaré explica para qué sirve esta geometría, y las definiciones de los §5 y §6.

> Tratemos de entender la naturaleza de esta ayuda. Las figuras suplen primero la debilidad de nuestro espíritu al llamar a los sentidos en su auxilio; pero no es solo eso. Se ha repetido muchas veces que la geometría es el arte de razonar bien sobre figuras mal hechas; aun así, estas figuras, para no engañarnos, deben cumplir ciertas condiciones: las proporciones pueden alterarse burdamente, pero las posiciones relativas de las diversas partes no deben trastocarse.
>
> El uso de las figuras tiene, pues, ante todo el fin de hacernos conocer ciertas relaciones entre los objetos de nuestro estudio, y esas relaciones son aquellas de las que se ocupa una rama de la geometría que se ha llamado "Analysis situs", y que describe la situación relativa de los puntos, de las líneas y de las superficies, sin ninguna consideración de su magnitud.
>
> Hay relaciones de la misma naturaleza entre los seres del hiperespacio; hay, pues, un "Analysis situs" de más de tres dimensiones, como lo han mostrado Riemann y Betti. Esta ciencia nos hará conocer ese género de relaciones, aunque ese conocimiento ya no pueda ser intuitivo, puesto que nuestros sentidos nos abandonan. Así, en ciertos casos, nos prestará algunos de los servicios que de ordinario pedimos a las figuras de la geometría.
>
> […]
>
> No creo, pues, haber hecho una obra inútil al escribir la presente memoria; solo lamento que sea demasiado larga; pero, cuando quise abreviar, caí en la oscuridad; preferí pasar por un poco charlatán.
>
> […]
>
> §5. Homologías. Consideremos una variedad V de p dimensiones, y sea W una variedad de q dimensiones, con q no mayor que p, que forma parte de V. Supongamos que la frontera completa de W se compone de λ variedades continuas de q − 1 dimensiones, v₁, v₂, …, vλ. Expresaremos este hecho con la notación v₁ + v₂ + … + vλ ∽ 0. […] Las relaciones de esta forma podrán llamarse homologías. Las homologías pueden combinarse como ecuaciones ordinarias.
>
> §6. Números de Betti. Diremos que las variedades v₁, v₂, …, vλ, de un mismo número de dimensiones y que forman parte de V, son linealmente independientes si no están ligadas por ninguna homología con coeficientes enteros. Si existen Pₘ − 1 variedades cerradas de m dimensiones que forman parte de V y son linealmente independientes, y si no existen más que Pₘ − 1, diremos que el orden de conexión de V respecto de las variedades de m dimensiones es igual a Pₘ.
>
> — Henri Poincaré, "Analysis situs", *Journal de l'École polytechnique*, 2.ª serie, 1 (1895), pp. 2–3 y 18–19 (traducción propia desde el francés)

**Preguntas guía.**

1. Poincaré dice que una figura puede tener las proporciones "burdamente alteradas" pero no las posiciones relativas. ¿Qué rasgo de un dibujo de un toro se puede deformar sin problema y cuál no?
2. ¿Qué servicio promete el "Analysis situs" en dimensiones donde ya no podemos dibujar? Relaciónalo con los datos de la sección 2 de la clase 01, que pueden tener cientos de coordenadas.
3. En el §5, la notación v₁ + v₂ + … + vλ ∽ 0 dice que esas variedades juntas son la frontera de algo. ¿Qué nombre tiene esa idea en la sección 4 de esta clase?
4. En el §6, Poincaré cuenta variedades "cerradas" que no están ligadas por ninguna homología. ¿Cuál de las dos condiciones corresponde a ser ciclo y cuál a no ser borde?
5. Poincaré define el orden de conexión Pₘ con un "menos uno" que parece extraño. Si en un toro hay dos curvas cerradas independientes, ¿cuánto vale P₁ según su definición? ¿Y el número de Betti b₁ de la sección 6?

**Comentario.** La frase "la geometría es el arte de razonar bien sobre figuras mal hechas" resume la actitud de todo este curso. Un dibujo de un toro en un pizarrón es una dona torcida, con las proporciones mal, pero cualquiera que lo vea sabe que tiene un agujero en medio y que se puede dar la vuelta al tubo. Esos rasgos, que sobreviven a cualquier dibujo mal hecho, son los que la homología cuenta. Y lo mismo pasa con una nube de puntos ruidosa: las posiciones exactas están mal hechas, pero la forma, si es real, sobrevive.

Las definiciones de Poincaré son las de la sección 4 en otro lenguaje. Una homología, en el §5, es la afirmación de que cierta combinación de variedades es la frontera de algo: la combinación es un **borde**. Las variedades "cerradas" del §6 son los **ciclos**, las que no tienen frontera. Y ser "linealmente independientes" en el sentido de Poincaré quiere decir que ninguna combinación de ellas es un borde. El número de Betti cuenta cuántos ciclos así hay, exactamente como la fórmula de rangos de la sección 4. La diferencia está en el "orden de conexión": Poincaré, siguiendo a Riemann, contaba un objeto de más, así que su Pₘ es nuestro bₘ más uno. En un toro hay dos curvas cerradas independientes, así que P₁ = 3 y b₁ = 2. La convención moderna, sin el uno sobrante, se impuso en el siglo XX porque hace que las fórmulas, como la de Euler–Poincaré, queden más limpias.

Hay dos cosas que Poincaré no tenía y que este curso sí usa. La primera es el operador borde como matriz. Poincaré trabajaba con variedades curvas y continuas, y en 1899, en un complemento a la memoria, pasó a cortarlas en pedazos simples y a escribir tablas de incidencia que dicen qué pedazo toca a cuál; esas tablas son las matrices de la sección 5. La segunda es la idea de que la homología es un grupo, o un espacio vectorial, y no solo una lista de números. Esa idea se le atribuye a Emmy Noether, que la propuso hacia 1925 en sus seminarios de Göttingen, y desde entonces la topología algebraica se volvió, de verdad, algebraica.

## 9. Coeficientes: por qué módulo 2

Poincaré usaba coeficientes enteros, y este curso usa Z₂. ¿Qué se gana y qué se pierde?

Se gana sencillez. Con Z₂ no hay orientaciones, no hay signos y los rangos se calculan con XOR, como en la sección 7. Con enteros hay que orientar cada símplice, elegir un orden de sus vértices, y el borde lleva signos alternados, ∂[a, b, c] = [b, c] − [a, c] + [a, b]. Además, el álgebra de matrices de enteros es más delicada que la de un cuerpo como Z₂, porque no siempre se puede dividir.

Se pierde una información que se llama **torsión**. El ejemplo clásico es el plano proyectivo, la superficie no orientable de la clase 02. Con la triangulación de 6 vértices de esa clase, el código de la sección 7 da los números de Betti [1, 1, 1] con Z₂. Con coeficientes racionales, donde la torsión desaparece por completo, los números serían [1, 0, 0]. ¿Quién tiene razón? Los dos. En el plano proyectivo hay una curva cerrada que no es borde de nada, pero que, recorrida dos veces, sí lo es. Con coeficientes enteros, la homología de dimensión 1 no es un número sino un grupo, el de los enteros módulo 2: hay un ciclo de "orden dos". Con Z₂ ese ciclo cuenta como un agujero, porque 2 = 0; con los racionales no cuenta, porque se puede dividir entre dos. Y la cavidad que Z₂ ve en dimensión 2 es la superficie entera, que con Z₂ es un ciclo porque no hace falta orientarla.

Las dos versiones respetan la fórmula de Euler–Poincaré: 1 − 1 + 1 = 1 y 1 − 0 + 0 = 1, que es la χ del plano proyectivo que calculó la clase 02. En las superficies orientables, como la esfera y el toro, no hay torsión, y Z₂ y los racionales dan los mismos números. En los datos reales la torsión es muy rara, y por eso casi todas las bibliotecas de homología persistente usan Z₂ por omisión. Pero conviene saber que existe: si alguna vez los números de Betti de un mismo complejo cambian al cambiar de coeficientes, la diferencia es torsión.

## 10. Un ciclo concreto, no solo un número

El número b₁ = 1 del anillo del ejercicio 7 dice que hay un agujero, pero no dice dónde está. Para muchas aplicaciones hace falta un **ciclo representante**: una cadena concreta que rodee el agujero. En el anillo, la circunferencia interior [3, 4] + [4, 5] + [3, 5] es un representante, y la exterior [0, 1] + [1, 2] + [0, 2] también. Son ciclos distintos, pero difieren en un borde, el de los seis triángulos del anillo juntos, así que representan el mismo agujero, como explica la respuesta del ejercicio 8.

Eso muestra que el representante no es único, y elegir uno bueno es un problema en sí mismo. Una elección natural es el ciclo más corto, el que usa menos aristas o tiene menor longitud total. Para la homología de dimensión 1 con Z₂ hay algoritmos eficientes que encuentran una base de ciclos más cortos; en dimensiones mayores el problema se vuelve muy difícil en general. En la práctica, cuando una biblioteca de persistencia reporta un agujero en un conjunto de datos, también puede devolver un ciclo que lo rodea, y ver qué puntos de los datos forman ese ciclo suele ser la parte más reveladora del análisis: dice qué estados de una población de neuronas, o qué configuraciones de una molécula, se recorren al dar la vuelta.

El código de la sección 7 se puede extender para devolver representantes. La eliminación gaussiana que calcula el rango de ∂₁ también encuentra combinaciones de aristas que se anulan: cada vez que una fila se reduce a cero, las filas que se sumaron forman un ciclo. Es lo que hacen las bibliotecas reales, guardando junto con cada fila la lista de símplices que la formaron.

## 11. Homología y el grupo fundamental

En la misma memoria de 1895, Poincaré introdujo otra herramienta: el **grupo fundamental**. En lugar de preguntar qué ciclos no son bordes, pregunta qué lazos, caminos cerrados que salen de un punto y vuelven, no se pueden encoger hasta el punto sin salirse del espacio. Dos lazos se consideran equivalentes si uno se puede deformar en el otro, y los lazos se componen recorriendo uno y después el otro.

La diferencia con la homología es que en el grupo fundamental el orden importa. En el plano con dos agujeros, dar la vuelta al primero y luego al segundo no es lo mismo que hacerlo al revés. La homología olvida ese orden, porque suma cadenas y la suma no depende del orden. Por eso el grupo fundamental es más informativo, pero también mucho más difícil de calcular: decidir si dos lazos son equivalentes es, en general, un problema que ninguna computadora puede resolver siempre. La homología, en cambio, se reduce a rangos de matrices.

Esta diferencia llevó a Poincaré a uno de los problemas más famosos de las matemáticas. En 1900 creyó haber demostrado que un espacio de tres dimensiones con la misma homología que la esfera tiene que ser la esfera. En 1904 encontró un contraejemplo, hoy llamado esfera de homología de Poincaré: un espacio con los números de Betti de la esfera de tres dimensiones pero con grupo fundamental no trivial. Corrigió entonces la pregunta: ¿un espacio cerrado de tres dimensiones en el que todo lazo se puede encoger es una esfera? Esa es la conjetura de Poincaré, que resistió casi cien años hasta que Grigori Perelman la demostró en 2003. La lección para este curso es modesta pero importante: los números de Betti son un resumen poderoso y fácil de calcular, pero no lo dicen todo sobre una forma.

## 12. Ejercicios
1. Escribe el borde del tetraedro [a, b, c, d] en Z_2.
2. Comprueba a mano que ∂∂[a, b, c, d] = 0.
3. El borde de un cuadrado tiene vértices 0, 1, 2, 3 y aristas [0, 1], [1, 2], [2, 3], [0, 3]. Escribe la matriz de ∂_1, calcula su rango y obtén b_0 y b_1.
4. Agrega al cuadrado del ejercicio 3 la diagonal [0, 2] y los triángulos [0, 1, 2] y [0, 2, 3]. ¿Qué números de Betti esperas? Compruébalo con el código.
5. Usa el código con la figura ocho de la clase 02. ¿Cuántos agujeros tiene? Comprueba que χ = b_0 − b_1.
6. La superficie del octaedro tiene los 8 triángulos [a, b, c] con a en {0, 1}, b en {2, 3} y c en {4, 5}. Calcula sus números de Betti.
7. Un anillo, la región entre dos circunferencias, se puede armar con los triángulos [0, 1, 3], [1, 3, 4], [1, 2, 4], [2, 4, 5], [0, 2, 5] y [0, 3, 5]. Calcula sus números de Betti y explica el resultado.
8. Si a una cadena cualquiera le sumas un borde, ¿sigue siendo un ciclo? ¿Por qué decimos que eso no cambia el agujero que representa?
9. Usa el código de la sección 7 con la triangulación del plano proyectivo de la clase 02, los triángulos [0, 1, 2], [0, 2, 3], [0, 3, 4], [0, 4, 5], [0, 5, 1], [1, 2, 4], [2, 3, 5], [3, 4, 1], [4, 5, 2] y [5, 1, 3]. ¿Qué números de Betti da? Comprueba la fórmula de Euler–Poincaré.
10. Traduce a la notación de esta clase la definición de Poincaré: si el orden de conexión de una superficie es P₁ = 5, ¿cuánto vale b₁? ¿Qué superficie orientable cerrada podría ser, según la fórmula χ = 2 − 2g de la clase 02?

## 13. Respuestas razonadas
1. [b, c, d] + [a, c, d] + [a, b, d] + [a, b, c]: las cuatro caras triangulares, es decir, la superficie del tetraedro.
2. Cada arista, por ejemplo [a, b], es cara de exactamente dos de esos triángulos ([a, b, c] y [a, b, d]), así que aparece dos veces y se cancela. Lo mismo pasa con las seis aristas.
3. Con columnas 0, 1, 2, 3, las filas son 1100, 0110, 0011 y 1001. La suma de las cuatro es cero y tres cualesquiera son independientes, así que el rango es 3. Entonces b_0 = 4 − 3 = 1 y b_1 = (4 − 3) − 0 = 1: una pieza y un agujero, como el triángulo hueco.
4. Es un disco: [1, 0, 0]. La diagonal crea un segundo ciclo, pero cada triángulo rellena uno, así que b_1 = (5 − 3) − 2 = 0.
5. El código da [1, 2]: una pieza y dos agujeros, uno por cada lazo. χ = 1 − 2 = −1, igual que en la clase 02.
6. [1, 0, 1], como la superficie del tetraedro. Las dos son esferas: una pieza, ningún agujero que no se pueda rellenar y una cavidad.
7. El código da [1, 1, 0]. Una pieza; un agujero, que es la circunferencia interior [3, 4] + [4, 5] + [3, 5], porque ningún triángulo cubre el centro; y ninguna cavidad. Como el círculo, el anillo tiene χ = 0: topológicamente es un círculo "engordado".
8. Sí, si la cadena era un ciclo: ∂(z + ∂c) = ∂z + ∂∂c = 0 + 0. Sumarle un borde solo desplaza el camino a través de una región llena, y sigue rodeando el mismo agujero. Por eso la homología no cuenta ciclos, sino ciclos **módulo bordes**: dos ciclos que difieren en un borde representan el mismo agujero.
9. El código da [1, 1, 1], y 1 − 1 + 1 = 1, igual que la χ = 6 − 15 + 10 = 1 que la clase 02 obtuvo contando símplices. Con coeficientes racionales los números serían [1, 0, 0], con la misma suma alternada: la diferencia es la torsión que explica la sección 9.
10. Como Pₘ = bₘ + 1, se tiene b₁ = 4. En una superficie orientable cerrada, b₀ = 1 y b₂ = 1, así que χ = 1 − 4 + 1 = −2. Con χ = 2 − 2g queda g = 2: es el toro de dos agujeros. Cada asa aporta dos curvas independientes, una alrededor del agujero y otra alrededor del tubo.

## 14. Conexión con la investigación
Los números de Betti son la base de casi todo el análisis topológico de datos. En neurociencia, Chaudhuri y colegas (2019) encontraron que la actividad de las neuronas de dirección de la cabeza vive en una forma con los números de Betti de un círculo, tanto en vigilia como en el sueño, y Gardner y colegas (2022) mostraron que la actividad de las células de rejilla vive en un toro, con Betti 1, 2, 1. En conectómica, Reimann y colegas (2017) usaron números de Betti de complejos de cliques para describir la estructura de microcircuitos de la corteza. En todos esos trabajos falta un ingrediente que todavía no vimos: los datos son puntos, no complejos, y hay que decidir a qué escala unirlos. Ese es el tema del módulo 02, la homología persistente, que junta lo que aprendiste en las tres clases de este módulo.

El paso de Poincaré, de contar figuras a contar relaciones entre ellas, tiene hoy una aplicación muy directa en las redes de sensores. Vin de Silva y Robert Ghrist mostraron en 2007 que, si cada sensor solo sabe qué otros sensores están cerca, la homología de un complejo construido con esa información basta para certificar que la red cubre toda una región sin huecos, sin conocer las posiciones de los sensores. Es la frase de la introducción de Poincaré llevada a la práctica: las proporciones pueden estar completamente desconocidas, pero las posiciones relativas bastan.

## Recursos para profundizar

**Texto completo de la lectura (gratuito, dominio público)**

- [Poincaré, "Analysis situs" (1895), en el archivo Henri Poincaré de la Universidad de Nantes](https://henripoincarepapers.univ-nantes.fr/chp/hp-pdf/hp1895je.pdf) — facsímil del original en francés; la introducción ocupa las tres primeras páginas y los §5 y §6 están en las páginas 18 y 19.

**Gratuitos**

- [Ghrist, *Elementary Applied Topology* (capítulos en PDF)](https://www2.math.upenn.edu/~ghrist/notes.html) — explica la homología con ejemplos aplicados y prepara el paso a la persistencia (inglés).
- [Hatcher, *Algebraic Topology*](https://pi.math.cornell.edu/~hatcher/AT/ATpage.html) — la sección 2.1 desarrolla la homología simplicial con coeficientes enteros, que generaliza lo que hicimos con Z_2 (inglés).

**Libro comercial opcional**

- [Edelsbrunner y Harer, *Computational Topology: An Introduction*](https://bookstore.ams.org/mbk-69) — el capítulo IV trata la homología y su cálculo con matrices (inglés).
