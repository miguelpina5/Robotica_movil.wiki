# Objetivo 

Programar una aspiradora de gama baja para que limpie una casa movíendose pseudoaleatoriamente por ella. Con él se logra una navegación pseudoaleatoria que estocásticamente cubre toda la casa, limpiándola.

# Estados del autómata

El sistema de control está dividido en cuatro estados principales. Cada estado define un comportamiento específico del robot y transiciones claras hacia otros estados en función del tiempo o de eventos de colisión.

## Estado SPIRAL

El robot avanza en espiral creciente.

La velocidad lineal aumenta gradualmente en cada iteración, mientras que la velocidad angular se mantiene constante.

Este patrón permite cubrir progresivamente más área de exploración.

## Transiciones:

Si se supera un tiempo límite predefinido, cambia al estado FORWARD.

Si se detecta una colisión mediante el bumper, cambia al estado BACKWARD.

## Estado BACKWARD

Tras detectar un choque, el robot retrocede en línea recta durante un breve periodo de tiempo.

Esta acción le permite separarse del obstáculo.

## Transición:

Pasado 1 segundo, cambia automáticamente al estado TURN.

## Estado TURN

El robot realiza un giro aleatorio:

La dirección del giro (izquierda o derecha) se elige aleatoriamente.

La duración del giro también es seleccionada de manera aleatoria dentro de un rango definido.

Esta aleatoriedad evita que el robot se quede atrapado en esquinas o patrones repetitivos.

Transición:

Una vez transcurrido el tiempo de giro, cambia al estado FORWARD.

## Estado FORWARD

El robot avanza en línea recta a velocidad constante.

Este estado le permite explorar nuevas áreas tras el giro o la espiral.

Transiciones:

Si se detecta colisión, cambia al estado BACKWARD.

Si transcurre un tiempo suficiente sin incidentes, vuelve al estado SPIRAL para reiniciar el patrón expansivo.

Funciones principales

El código está organizado en funciones que representan comportamientos concretos y utilidades para la gestión de estados.

change_state(new_state)

Reinicia las variables de control y establece un nuevo estado en el autómata.
Devuelve velocidades lineales y angulares inicializadas a cero, el contador de vuelta y el estado actualizado.

check_crash()

Comprueba el sensor bumper para detectar colisiones.
Devuelve un valor booleano (True si hay choque, False en caso contrario).

spiral_state(...)

Implementa la lógica del estado SPIRAL.
Aumenta progresivamente la velocidad lineal y mantiene una velocidad angular fija para trazar una espiral.
Gestiona la transición hacia FORWARD tras un tiempo límite o hacia BACKWARD si hay colisión.

backward_state(...)

Controla el estado BACKWARD.
Ordena al robot moverse hacia atrás durante un segundo y después lo envía al estado TURN.

turn_state(...)

Define el comportamiento del estado TURN.
Selecciona de forma aleatoria una dirección y un tiempo de giro.
Durante ese tiempo, aplica la velocidad angular correspondiente.
Finalizado el giro, cambia al estado FORWARD.

forward_state(...)

Gestiona el estado FORWARD.
Hace que el robot avance en línea recta durante un tiempo fijo.
Si encuentra una colisión, pasa a BACKWARD.
Si transcurre el tiempo definido sin incidentes, pasa a SPIRAL.

main()

Es el bucle principal del programa.
Inicia el sistema en el estado SPIRAL y va ejecutando las funciones correspondientes a cada estado, aplicando las transiciones descritas.
El bucle se ejecuta de manera indefinida mientras se mantiene la frecuencia de control con Frequency.tick().

Ajustes configurables

Los parámetros principales que se pueden modificar para adaptar el comportamiento del robot son:

Incremento de la velocidad lineal en SPIRAL: determina la rapidez con la que crece el radio de la espiral.

Velocidad angular en SPIRAL: ajusta el grado de curvatura de la espiral.

Duración de los estados:

SPIRAL: tiempo máximo antes de pasar a FORWARD.

BACKWARD: tiempo de retroceso tras un choque.

TURN: rango de segundos para el giro aleatorio.

FORWARD: duración del avance antes de volver a SPIRAL.

Estos valores son fácilmente editables dentro de cada función de estado.

Conclusión

Este proyecto muestra cómo un robot móvil puede conseguir un comportamiento autónomo básico con un modelo de control reactivo sencillo.
Mediante un autómata de estados finitos y un reducido conjunto de reglas, el robot es capaz de explorar, reaccionar ante colisiones y evitar quedar bloqueado.

El enfoque no genera rutas óptimas ni construye un mapa del entorno, pero resulta eficaz en entornos acotados donde lo importante es la reacción inmediata y continua al entorno.
