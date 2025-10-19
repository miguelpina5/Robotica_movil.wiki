# Objetivo 

Programar un coche de Fórmula 1, equipado con una cámara frontal, para que recorra un circuito de carreras que tiene una línea roja en el medio de la pista. Se programará uno o varios controladores PID para gobernar la velocidad lineal del coche (V) y la velocidad angular (W).


# Problemas

Durante la realización de la práctica, me enfrenté a diferentes problemas:

- **Oscilaciones:** al principio, no conseguía estabilizar el coche y que fuese rápido al mismo tiempo. El error lo calculaba con respecto a un punto de la línea cercana al coche. Después de varios días y pruebas, llegué a la conclusión de que si calculaba el error con un punto más alejado, el coche se anticipaba a la situación y actuaba mucho más rápido. Con este nuevo método conseguí una gran diferencia en la estabilidad del coche y, al mismo tiempo, incrementar bastante la velocidad.

- **Detección de curvas y rectas:** después de conseguir que el coche fuese con pocas oscilaciones, me faltaba más velocidad. Al detectar diferentes tipos de línea, podía dar más velocidad en las rectas y menos en las curvas, consiguiendo así estabilidad y rapidez. Esto lo conseguí mirando dos puntos diferentes: uno cercano al coche y el otro al final de la línea. Después diferencié entre curvas cerradas y abiertas para dar aún más velocidad. Al principio fue un poco lioso tener que diferenciar cada una teniendo en cuenta el error, pero al terminarlo, se nota mucho la diferencia.

- **Ruido:** muchas veces, estando en un tipo de línea, detectaba otra por el valor del error. Para solucionarlo, introduje una variable que guardaba la cantidad de veces que se había detectado una línea, evitando así el ruido y asegurándome de estar en la línea correcta.

- **PID:** tener un solo PID hacía que el coche fuese muy lento, porque el término proporcional debía ser elevado en curvas y menor en rectas. Al usar solo uno no se conseguía mucha estabilidad. En cambio, cuando añadí tres controladores (uno para cada tipo de línea) tuve más libertad para regular la oscilación del coche dependiendo de la situación en la que estuviese.


# Conclusión

Este proyecto ha sido muy divertido y estresante. Al principio me costó bastante, pero en cuanto fui entendiendo mejor el funcionamiento del coche, el control mejoró mucho, consiguiendo un comportamiento rápido y estable. En las curvas se suele desviar un poco debido a la alta velocidad en las rectas, pero el coche consigue corregir rápidamente el error con apenas oscilaciones.


# Vídeo de prueba

Vídeo de ejemplo para demostrar la ejecución del F1 en el circuito simple.

https://github.com/user-attachments/assets/1c0cb50a-bc60-4307-bfac-b9d044dbd7de


