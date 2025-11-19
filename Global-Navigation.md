# Objetivo 

Programar un coche autónomo, equipado con un sensor GPS y un mapa de la ciudad, para que ejerza de taxi autónomo siendo capaz de planificar su navegación desde el lugar en el que se encuentra hasta otro punto de la ciudad como destino utilizando el algoritmo de Gradient Path Planning. 


# Problemas

Durante la realización de la práctica, me enfrenté a diferentes problemas:

- **Navegación:** la funcion `get_best_local_target` fue uno de los aspectos más problemáticos.En muchas ocasiones la ruta quedaba bloqueada en un bucle infinito porque ningún vecino tenía un coste menor que la casilla actual, impidiendo que el coche avanzara correctamente.
Para solucionarlo, implementé una lista de prioridad con todos los vecinos válidos (es decir, aquellos que no son obstáculos). Si ningún vecino tiene un coste inferior, se selecciona el mejor de la lista, es decir, el de menor coste.
Gracias a este enfoque la ruta deja de bloquearse y siempre se completa adecuadamente, el recorrido.

- **Penalización:** al principio aplicaba la misma penalización alrededor de los obstáculos en todas las direcciones. Tras varias pruebas, observé que era mejor usar penalizaciones altas justo al lado de la pared y reducirlas gradualmente a medida que aumentaba la distancia. Esto genera un comportamiento más realista y evita que el camino pase excesivamente cerca de los obstáculos.
Además, decidí que en las esquinas la penalización debía aplicarse en un rango menor de píxeles. Llegué a esta conclusión porque los giros eran demasiado bruscos y, en zonas estrechas, el aumento de coste bloqueaba posibles trayectorias.


# Conclusión

Esta práctica me permitió comprender mejor cómo funcionan los algoritmos de navegación global, especialmente Gradient Path Planning. Aunque al principio fue complejo de entender, una vez interiorizado su funcionamiento la dificultad disminuyó notablemente.
Personalmente, me ha gustado mucho la práctica, ya que representa una situación muy realista y aplicable a los sistemas de navegación autónoma que existen actualmente.


# Vídeo de prueba

Vídeo de ejemplo demostrando la ejecución del programa.
En él se observa cómo el robot llega al primer destino y espera a que se seleccione otro. Durante el segundo recorrido, se cambia el destino a mitad de camino y el robot vuelve a realizar el algoritmo desde su posición actual.

El vídeo esta x2 para ver todo el funcionamiento más rápido.


https://github.com/user-attachments/assets/3203a891-ed96-44e6-ae39-52e0c3bfa621




