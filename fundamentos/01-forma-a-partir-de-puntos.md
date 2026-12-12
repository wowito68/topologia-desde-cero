---
title: "01 · Forma a partir de puntos"
layout: default
nav_order: 1
permalink: /fundamentos/forma-a-partir-de-puntos/
parent: "01 · Fundamentos"
---
# 01 · Forma a partir de puntos: distancia, escala y componentes

**Duración sugerida:** 70–90 minutos.

**Requisitos previos:** distancia entre dos puntos del plano; Python básico.

**Herramientas:** papel cuadriculado y calculadora; Python opcional.

## Qué aprenderás

- Explicar qué rasgos de una forma le interesan a la topología y cuáles ignora.
- Representar datos como una nube de puntos con una distancia.
- Agrupar los puntos a una escala ε y contar sus componentes conexas.
- Encontrar las escalas en las que dos grupos se unen.
- Explicar por qué no existe una escala correcta y por qué eso lleva a la idea de persistencia.

## 1. Intuición: lo que la topología mira

La geometría mide longitudes, ángulos y áreas. La topología se queda con lo que sobrevive cuando estiras o doblas una figura sin romperla ni pegarla: **cuántas piezas** tiene, **cuántos agujeros** encierra y **cuántas cavidades** tiene por dentro.

Con esa mirada, un círculo y un cuadrado son la misma forma: los dos son una sola pieza con un agujero. Una taza con asa y una dona también: una pieza, un agujero que la atraviesa. En cambio, un círculo y un disco lleno son distintos, porque el disco no tiene agujero.

Esto importa para los datos porque las mediciones reales tienen ruido. Si una nube de puntos traza un anillo, la posición exacta de cada punto cambia de un experimento a otro, pero el anillo sigue ahí. La topología busca justamente esos rasgos que no dependen de los detalles.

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

## 7. Ejercicios

1. Calcula a mano la distancia entre (5, 6) y (10, 0). ¿Es menor que 6.40?
2. Para los puntos (0, 0), (2, 0), (4, 0), (10, 0) y (11, 0), ¿cuántas componentes hay con ε = 1, 2, 5 y 6?
3. ¿Cuál es la lista de fusiones de los puntos del ejercicio 2? ¿En qué intervalo de escalas se ven exactamente dos grupos?
4. Agrega el punto (8, 2) a la nube de la clase. Sin programar, ¿qué fusión tardía cambia y por qué?
5. Toma los seis vértices de un hexágono regular de lado 1. ¿Cuál es su lista de fusiones? ¿Qué rasgo obvio de esa forma no aparece en ella?
6. Modifica el código para usar la distancia de Manhattan, que suma cuánto difieren las coordenadas, cada diferencia sin signo: de (1, 1) a (4, 3) es 3 + 2 = 5. ¿Cambia la lista de fusiones de la nube de la clase?

## 8. Respuestas razonadas

1. √((10 − 5)² + (0 − 6)²) = √61 ≈ 7.81. Es mayor que 6.40, así que no es la distancia más corta entre B y C.
2. Con ε = 1: (10, 0) y (11, 0) se unen; hay 4 componentes. Con ε = 2: los tres primeros puntos se unen; hay 2. Con ε = 5: siguen 2. Con ε = 6: (4, 0) alcanza a (10, 0); hay 1.
3. 1, 2, 2, 6. Hay exactamente dos grupos para ε entre 2 y 6 (sin incluir el 6), un intervalo largo: es el rasgo más claro de esa nube.
4. (8, 2) queda a √8 ≈ 2.83 de (10, 0) y a √13 ≈ 3.61 de (6, 5). Primero se une a C, y luego ese par se une a B: la lista termina en 2.83, 3.61 y 5.66. Ahora la fusión de C con el resto ocurre a 3.61 en lugar de 6.40, y es anterior a la de A con B. El punto nuevo hace de puente y C deja de verse aislado.
5. Las cinco fusiones valen 1: todos los vecinos del hexágono están a distancia 1. La lista no muestra el **agujero** del centro, aunque es lo más visible de la figura. Contar componentes solo mide piezas; para ver agujeros necesitamos triángulos y homología, que son las dos clases siguientes.
6. Dentro de los racimos las fusiones siguen valiendo 1, porque los vecinos difieren en una sola coordenada. Las tardías cambian: de A a B, de (1, 1) a (5, 5), 4 + 4 = 8; de B a C, de (6, 5) a (10, 0), 4 + 5 = 9, y de A a C, de (1, 0) a (10, 0), también 9. La lista queda 1, 1, 1, 1, 1, 8, 9. El número de grupos y su orden de unión no cambian; las escalas sí. La topología que veas depende de la distancia que elijas.

## 9. Conexión con la investigación

El conteo de componentes a todas las escalas es exactamente la **homología persistente de dimensión 0**, el primer resultado que calculan herramientas como Ripser o GUDHI, y coincide con el agrupamiento jerárquico de enlace simple que se usa en estadística. En neurociencia, la misma pregunta aparece al analizar la actividad de muchas neuronas: cada instante es un punto en un espacio de cientos de dimensiones, y ver si esos puntos forman grupos, un anillo o un toro dice qué variable codifica la población. La próxima clase da el paso que falta para ver agujeros: rellenar el espacio entre los puntos con triángulos.

## Recursos para profundizar

**Gratuitos**

- [Ghrist, *Elementary Applied Topology* (capítulos en PDF)](https://www2.math.upenn.edu/~ghrist/notes.html) — un recorrido aplicado por complejos, homología y persistencia; el autor ofrece los capítulos en PDF para uso personal (inglés).
- [Hatcher, *Algebraic Topology*](https://pi.math.cornell.edu/~hatcher/AT/ATpage.html) — el texto clásico, libre en línea; para este curso basta el capítulo 0 sobre ideas geométricas (inglés).

**Libro comercial opcional**

- [Edelsbrunner y Harer, *Computational Topology: An Introduction*](https://bookstore.ams.org/mbk-69) — la referencia del área para algoritmos; el capítulo I trata grafos y el VII, la persistencia (inglés).
