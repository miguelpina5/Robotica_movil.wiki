# Objetivo 

Programar una aspiradora de gama baja para que limpie una casa movíendose de forma pseudoaleatoria por ella. Como el robot no consta de ningún tipo de percepción de ubicación, se emplea una máquina de estados finitos (FSM) para gestionar su comportamiento.

# Estados del robot

## Estado: SPIRAL

El robot avanza en espiral creciente. Esto lo conseguimos aumentando la velocidad lineal gradualmente en cada iteración, mientras que la velocidad angular se mantiene constante.

Este patrón permite cubrir progresivamente más área de exploración.

### Transiciones:

- Si se supera un tiempo límite predefinido, cambia al estado FORWARD.
- Si se detecta una colisión mediante el bumper, cambia al estado BACKWARD.

## Estado: BACKWARD

Tras detectar un choque, el robot retrocede en línea recta durante 1 segundo para alejarse del obstáculo.

### Transición:

- Pasado 1 segundo, cambia automáticamente al estado TURN.

## Estado: TURN

El robot realiza un giro aleatorio.

En la primera iteración del estado se calcula:
- La dirección del giro (izquierda o derecha) se elige aleatoriamente.
- La duración del giro también es seleccionada de manera aleatoria dentro de un rango definido de tiempo.

Con esto conseguimos el movimiento pseudoaleatorio de la aspiradora.

### Transición:

- Una vez transcurrido el tiempo de giro, cambia al estado FORWARD.

## Estado FORWARD

El robot avanza en línea recta a velocidad constante. Este estado le permite explorar nuevas áreas tras el giro o la espiral.

### Transiciones:

- Si se detecta colisión, cambia al estado BACKWARD.
- Si transcurre un tiempo suficiente sin incidentes, vuelve al estado SPIRAL para reiniciar el patrón expansivos

# Problemas

Durante la realización de la práctica, me enfrenté a diferentes problemas:
- **Calculo del ángulo:** mi idea principal era calcular un ángulo aleatorio de giro. Después de darle varias vueltas, me di cuenta que haciendo que gire por un tiempo determinado conseguía la misma aleatoriedad y de una forma mucho más sencilla y menos costosa.

- **Estado BACKWARD:** en principio miraba a ver si en este estado chocaba, pero no tenía en cuenta que si miraba el valor del bumper justo al cambiar a este estado, me iba a devolver que estaba presionado. Para esto decidí no mirar el estado del bumper y retroceder lentamente durante un segundo, así me alejaba de la pared y no colisionaba con otro objeto.


# Conclusión

Este proyecto muestra cómo un robot móvil puede conseguir un comportamiento autónomo básico con un modelo de control reactivo sencillo.
Mediante un autómata de estados finitos y un reducido conjunto de reglas, el robot es capaz de explorar, reaccionar ante colisiones y evitar quedar bloqueado. Sin embargo, es muy poco eficiente. Como el robot no sabe donde está, no evita los lugares ya explorados, esto provoca un comportamiento extremadamente extenso y poco práctico.

# Vídeo de prueba

Vídeo de ejemplo para demostrar la ejecución. Representa el funcionamiento del robot durante 12 minutos, para limpiar toda la casa sería necesario un tiempo de ejecución de varias horas.

https://github.com/user-attachments/assets/2b8f4e7a-6ae5-4b7b-aa39-1c49590ebb49

