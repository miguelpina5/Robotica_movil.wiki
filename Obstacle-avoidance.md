# Objetivo 

Programa un coche de Fórmula1, equipado con un sensor laser y un sensor GPS, para que recorra un circuito de carreras con valla en los laterales y con otros coches como obstáculos a lo largo del recorrido. Usando el algoritmo de navegación local VFF con fuerzas virtuales para gobernar la velocidad lineal del coche (V) y la velocidad angular (W) en cada iteración.


# Problemas

Durante la realización de la práctica, me enfrenté a diferentes problemas:

- **Fuerzas:** al inicio, la fuerza atractiva resultaba mucho mayor que la repulsiva, lo que provocaba que el vehículo ignorase los obstáculos. Para corregirlo, normalicé ambos vectores de fuerza, de forma que solo representasen la dirección (sin depender de la magnitud).
Posteriormente, el efecto de cada fuerza se reguló mediante las constantes alpha (atractiva) y beta (repulsiva), que definen la prioridad del objetivo y al evitar las colisiones.

# Conclusión

Esta práctica permitió comprender cómo los algoritmos de navegación reactiva, como VFF. En un entorno con varios coches como obstáculo, priorizar la seguridad implicó reducir la velocidad lineal máxima del vehículo para evitar colisiones.
El resultado fue un comportamiento estable y realista, donde el coche logra seguir la pista ajustando su trayectoria de manera continua ante los diferentes obstáculos.


# Vídeo de prueba

Vídeos de ejemplo para demostrar la ejecución desde diferentes ángulos (vídeos en x2)

https://github.com/user-attachments/assets/d84f1705-116f-4acc-b733-5757163554ac

https://github.com/user-attachments/assets/d6ab4ffe-6a0d-4901-a123-a16513e45021


