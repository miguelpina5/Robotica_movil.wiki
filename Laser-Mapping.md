# Objetivo 

Programar un robot móvil equipado con un sensor láser y autolocalización (HAL.getOdom) para que sea capaz de explorar de forma autónoma una nave industrial y construir un mapa de ocupación probabilístico en forma de rejilla.


# Problemas

Durante la realización de la práctica, me enfrenté a diferentes problemas:

- **Mapa:** Al inicio no conseguía representar correctamente los obstáculos. El principal problema era que los rayos del láser se sobrescribían entre sí, provocando que las celdas ocupadas se marcaran erróneamente como libres.
Para solucionarlo, separé claramente el tratamiento de:

  - Las celdas recorridas por el rayo (actualizadas como libres).

  - El punto final del rayo (actualizado como ocupado).
Además, limité la acumulación de evidencias mediante saturación, evitando que una sola observación dominara el mapa.

- **Busqueda:** El diseño del comportamiento de exploración fue otro reto. En algunos casos el robot tendía a repetir trayectorias o quedarse oscilando cerca de obstáculos. Para resolverlo, se implementó una lógica de navegación reactiva basada en detección frontal y giros controlados, permitiendo cubrir progresivamente toda la nave.


# Conclusión

Esta práctica ha sido muy útil para comprender en profundidad cómo se construyen los mapas de ocupación probabilísticos y cómo influyen tanto el modelo sensorial como la localización del robot en el resultado final.

Aunque al principio fue complicado ajustar correctamente la actualización de celdas y evitar errores en la fusión de evidencias, una vez entendido el uso de log-odds y la saturación, el comportamiento del sistema se volvió mucho más estable y coherente.

En general, ha sido una práctica muy ilustrativa y realista, ya que reproduce problemas habituales en robótica móvil real, como el ruido sensorial y la acumulación de errores de localización.


# Vídeo de prueba

El vídeo esta x2 para ver todo el funcionamiento más rápido.


https://github.com/user-attachments/assets/083bd4ba-ff6c-41a3-9ba1-b449a0103aff

