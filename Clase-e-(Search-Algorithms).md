 Búsqueda secuencial
- Es el algoritmo de búsqueda más simple
- Utilizado para buscar un elemento en una lista o vector
- Tiene una complejidad O (n)

Búsqueda binaria
- Encuentra un número en un orden formación
- Compara el elemento de entrada con el medio de la matriz.
- Si el elemento de entrada coincide devolver el índice a eso elemento

Búsqueda de interpolación
- Modificación de la búsqueda binaria
- En cada paso intenta calcular dónde número puede ser.

Hashing
- Mapea grandes conjuntos de datos en pequeños conjuntos.
- Es un método de búsqueda rápido
- Función hash permite buscar y asignar un indexar a un valor clave

Pathfinding
- Encuentra la ruta más corta entre dos puntos.
- Utilizado para resolver laberintos
- Se basa en el algoritmo dijkstra
- Podemos abstraer su funcionalidad diciendo que es un algoritmo que explora sus adyacentes nodos y seleccionando el más cercano

Pathfinding
- Generalmente se implementa como un algoritmo que corren sobre una matriz.
- Cada celda de la matriz es un nodo.
-Este tipo de algoritmo se usa en estrategia juegos.

Pathfinding, Rebote aleatorio
- El algoritmo intenta ir directamente a la meta, si encuentra un obstáculo toma un adyacente aleatorio celular e intenta nuevamente.
- Por lo general, este algoritmo no encuentra el objetivo.

Pathfinding, Seguimiento de objetos
Estrategia de resolución de laberintos
- "Si sigue la pared a su izquierda o derecha, eventualmente llegarás al final de la laberinto"
- Básicamente, vaya directamente a la meta y cuando encuentra un obstáculo, selecciona un muro y rodea el obstáculo hasta que tengas un camino para ir directamente al objeto.

Breadth-First Search
- Basado en la búsqueda de gráficos
- El problema tiene una celda inicial y una meta célula, desde la célula inicial, visite las células a la una salto de distancia
- Si no encuentra el objetivo, visite las celdas en dos celdas de distancia, si no encuentras el objetivo, visitar las celdas en tres saltos y así sucesivamente. Detente cuando encuentres el objetivo

Pathfinding, Breadth-First Search
Si hay un camino hacia la meta, este algoritmo lo encontrare
- ineficiente
- Movimientos diagonales vs horizontales y verticales se mueve

Mejor camino heurístico
- Basado en la distancia más cercana al objetivo.
- El algoritmo tomará una mejor decisión, procesará menos células, tomará menos tiempo para realiza el cálculo y obtendrás una ruta mucho más inteligente
- Este algoritmo quizás no encuentre el camino óptimo

Algoritmo
Agregue el punto de partida a una lista abierta de elementos.
- Compruebe los cuadrados transitables adyacentes, agregue los cuadrados a la lista abierta, guarde el punto de partida como padre de estos cuadrados.
- Eliminar el punto de partida de la lista abierta y agregarlo a la lista de cierre
- Obtenga uno de los cuadrados adyacentes en la lista abierta y repita el proceso

Pathfinding, A *: Puntuación de ruta
F = G + H
-G = costo de movimiento para moverse desde punto de partida a un cuadrado dado en la cuadrícula
-H = costo estimado para pasar de un determinado cuadrado en la cuadrícula al destino final (Heurístico)

:) 