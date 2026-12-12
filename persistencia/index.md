---
title: "02 · Persistencia"
layout: default
nav_order: 3
permalink: /persistencia/
---
# 02 · Persistencia

El módulo 01 calculó piezas y agujeros de un complejo ya dado. Con datos reales no hay complejo: hay una nube de puntos, y la forma que vemos depende de la escala a la que la miramos. Este módulo construye complejos a partir de puntos, los mira a todas las escalas a la vez y se queda con los rasgos que **persisten** a lo largo de muchas escalas.

## Objetivos del módulo

Al terminar podrás construir el complejo de Vietoris–Rips de una nube de puntos, ordenar sus símplices en una filtración, calcular la homología persistente con la reducción de la matriz de borde y leer un código de barras o un diagrama de persistencia para separar la señal del ruido.

## Secuencia de clases

1. El complejo de Vietoris–Rips: de puntos a formas a una escala dada.
2. Filtraciones y códigos de barras: el algoritmo de la homología persistente.
3. Diagramas de persistencia: señal, ruido y estabilidad.

## Convención de cada clase

Objetivos → intuición → definición → ejemplo a mano → código → ejercicios → respuestas → conexión con la investigación.

## Notación

ε es la escala. VR(ε) es el complejo de Vietoris–Rips a escala ε. Una barra [b, d) dice que un rasgo nace en la escala b y muere en la escala d; su **persistencia** es d − b.

**Clases disponibles**

- [01 El complejo de Vietoris–Rips]({{ "/persistencia/vietoris-rips/" | relative_url }})
- [02 Filtraciones y códigos de barras]({{ "/persistencia/codigos-de-barras/" | relative_url }})
- [03 Diagramas de persistencia]({{ "/persistencia/diagramas/" | relative_url }})

Cada clase incluye lecturas gratuitas específicas y libros comerciales opcionales. No necesitas comprar libros para seguir el curso.

[Ir a la primera clase]({{ "/persistencia/vietoris-rips/" | relative_url }})
