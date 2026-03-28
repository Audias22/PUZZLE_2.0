Este proyecto es un agente que resuelve el juego del 8-puzzle de forma automática usando el algoritmo de búsqueda A*. El agente evalúa cada movimiento posible y elige siempre el camino más corto hacia la solución.
Se implementaron dos funciones heurísticas que el agente usa para estimar qué tan lejos está del estado objetivo:

Distancia Manhattan: suma cuántos pasos necesita cada pieza para llegar a su posición correcta.
Piezas fuera de lugar: cuenta cuántas piezas no están donde deberían estar.
