# Objetivo 

Programar un robot móvil equipado con cámara y odometría para que sea capaz de autolocalizarse de forma fiable en un entorno doméstico donde existen balizas visuales tipo AprilTag distribuidas por el escenario.


# Problemas

Durante la realización de la práctica, me enfrenté a diferentes problemas:

- **Perspective-n-Point:** Uno de los principales retos fue entender correctamente qué devolvía el algoritmo PnP. Inicialmente, la interpretación de los vectores de rotación (rvec) y traslación (tvec) no era correcta, lo que provocaba errores importantes en la estimación de la posición.
Tras analizarlo con más detalle, se corrigió el uso de las matrices de rotación y la transformación entre sistemas de referencia, representando correctamente la pose relativa mediante una matriz RT.


# Conclusión

Esta práctica ha permitido comprender en profundidad cómo funciona la autolocalización visual basada en marcas, y especialmente el papel del algoritmo Perspective-n-Point en la estimación de pose. Es muy completa y realista, combina percepción, geometría 3D y navegación, y refleja fielmente técnicas utilizadas en robots móviles reales.

# Vídeo de prueba


https://github.com/user-attachments/assets/223671e4-5919-4ee7-af59-374c022917c8

