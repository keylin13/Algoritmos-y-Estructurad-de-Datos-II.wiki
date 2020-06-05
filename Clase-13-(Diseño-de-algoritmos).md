¿Qué es el diseño?
- Un plano o dibujo producido para mostrar el aspecto y las funciones de un objeto antes de que se construya
- Propósito, planificación o intención que existe detrás de una acción, hecho u objeto material.

Este proceso implica algunos pasos importantes:
- Formulación del problema con suficiente precisión matemática Pregunta concreta y empezar a pensar en algoritmos para resolver el problema.
- Diseño de un algoritmo para el problema.
- Analizando el algoritmo para verificar si es correcto y evaluar la eficiencia del algoritmo.
- Son muy útiles para evaluar la complejidad inherente de un problema y en la formulación de un algoritmo para resolverlo.
- Familiarizarse con estas técnicas de diseño es un proceso gradual proceso.
- Con experiencia, es fácil asociar los problemas con categorías.

### Divide y venceras
- Divide. Romper el problema en varias partes.
- Conquistar. Resuelve el problema en cada parte recursivamente.
- Combina las soluciones de subproblemas en una solución global.
Otros ejemplos
- Quicksort. El algoritmo elige un elemento pivote, reorganiza los elementos de la matriz. Todos los elementos más pequeños que los elegidos.
- El elemento pivote se mueve hacia el lado izquierdo del pivote, y todo más grande
- Los elementos se mueven hacia el lado derecho. Finalmente el algoritmo ordena recursivamente las submatrices a la izquierda y a la derecha del pivote
- Algoritmo de Strassen. Algoritmo para multiplicar dos matrices.
- Algoritmo de Karatsuba. Permite calcular el producto de dos números grandes usando tres multiplicaciones de pequeños números,algunas adiciones y cambios de dígitos. 

Backtracking 

`Tratando sistemáticamente y eliminando posibilidades.`
- Encuentra todos o algunas soluciones
- Utilizado ampliamente por idiomas como Prolog.
- El retroceso natural es un algoritmo recursivo.

Otros ejemplos
- El problema del recorrido del caballero. El caballero se coloca en el primer bloque de un tablero vacío y moviéndose las según reglas del ajedrez. Debe visitar cada plaza exactamente una vez.
- Laberintos. Encuentra la salida en un laberinto.
- Problema de gráfico para colorear. Dado un gráfico no dirigido y un número m, determine si la gráfica se puede colorear con la mayoría de los colores de tal manera que no haya dos vértices adyacentes
- El gráfico está coloreado con el mismo color.

Diferentes enfoques para el mismo problema.
Hay problemas que pueden abordarse con diferentes enfoques. Por ejemplo, el problema de la mochila se puede resolver usando:
- Programación dinámica 
- Retroceso 
- Algoritmos genéticos

### Algoritmos Heurísticos
Algoritmos que encuentran soluciones que están garantizadas para ser optimo.
- Escenarios donde se puede sacrificar la precisión por el rendimiento.
- También se llama algoritmos aproximados.
Ejemplos de algoritmos heurísticos:
- Algoritmos genéticos.
- Algoritmos codiciosos.

Algoritmos genéticos
- Los algoritmos genéticos (GA) son búsquedas heurísticas adaptativas algoritmo basado en las ideas evolutivas de la selección natural y genética.
- Representan una explotación inteligente de una búsqueda aleatoria, solía resolver problemas de optimización.
- No completamente al azar. Explotan la información histórica para dirigir la búsqueda
- Esto simula el proceso de selección natural. Utilizar técnicas inspirado en la biología evolutiva, como la herencia, la mutación, selección y recombinación.

Algoritmos codiciosos
En algunos casos no proporcionan una óptima solución.
- La solución óptima depende de una función heurística.

Algoritmos Probabilísticos
- Algoritmos que usan números aleatorios para decidir qué hacer 
- Encontrar la solución óptima requiere demasiado tiempo o recursos
- Incluso con la misma entrada, el comportamiento del algoritmo variará encada ejecución. El tiempo de ejecución y el resultado también pueden variar.