##  Objetivo
El objetivo de este ejercicio es desarrollar un algoritmo de navegación que permita a un robot explorar de forma autónoma un entorno de almacén mientras genera un mapa preciso del área utilizando datos de un sensor LIDAR, simulando un algoritmo de SLAM.

<img width="500" alt="imagen" src="https://github.com/user-attachments/assets/12894071-67b0-438e-9b43-d6712d025a57" />


## Algoritmo implementado
Se ha implementado una arquitectura basada en una máquina de estados para gestionar el comportamiento de navegación del robot, permitiéndole tomar decisiones autónomas en función de la información sensorial recibida y de las condiciones del entorno. Cada estado define una acción concreta del robot (como avanzar o girar), y las transiciones entre ellos se producen en respuesta a eventos detectados mediante el laser, garantizando así un desplazamiento seguro y eficiente dentro del entorno de exploración.

Además, para la construcción y actualización del mapa del entorno, se ha empleado la regla de actualización de Bayes. Este enfoque probabilístico permite fusionar las lecturas del sensor LIDAR de manera coherente, incrementando o disminuyendo la probabilidad de ocupación de cada celda del mapa según la evidencia observada. Como resultado, se genera una representación más precisa y robusta del entorno, mejorando la capacidad del robot para localizar obstáculos, reconocer zonas desconocidas y planificar rutas de navegación más fiables.


## Navegación

Para la navegación, se ha desarrollado una máquina de estados compuesta por tres estados principales que regulan el comportamiento autónomo del robot durante el proceso de exploración. En el estado `FORWARD`, el robot se desplaza hacia adelante manteniendo una velocidad constante mientras monitoriza de forma continua la distancia a los obstáculos a través del sensor LIDAR. Si dicho sensor detecta un objeto a una distancia igual o inferior a un metro en la zona frontal (en un rango de 15 grados), se produce la transición automática al estado `TURN`, en el cual el robot ejecuta un giro de 90 grados con el objetivo de modificar su rumbo y evitar la colisión. Una vez completada la maniobra de giro, el sistema retorna nuevamente al estado FORWARD para continuar con la exploración del entorno y la construcción del mapa.

Finalmente, cuando el proceso de mapeado concluye y se determina que el entorno ha sido completamente explorado, el robot entra en el estado STOP. En esta fase, el movimiento se detiene por completo y el sistema procede a exportar el mapa generado a un archivo de imagen en formato PNG, dando por finalizada la tarea de navegación autónoma.

Esta es una pequeña representación de la navegación del robot:


https://github.com/user-attachments/assets/39ceb4e5-0c32-4292-97c9-971d38f29740

Como se ha usado la `yaw` del robot y del odom para calcular el giro, nunca gira exactamente 90 grados porque la odometría siempre tiene un pcoode ruido. Es por eso que en el vídeo no se un rectángulo perfecto.


## Creación del mapa

Para la generación del mapa ocupamos un sensor láser cuyo alcance máximo es de aproximadamente 3.5 metros. En nuestro sistema se trabaja con un umbral de 1 metro: cuando el láser detecta un obstáculo a una distancia menor o igual a dicho umbral, la celda asociada se marca como ocupada (representada en color negro). En caso contrario, la celda se considera libre (representada en color blanco).

La actualización del estado de ocupación de cada celda no se realiza de manera determinista, sino probabilística. Para ello se emplea un modelo de celdas de ocupación basado en el logaritmo del cociente de probabilidades (log-odds), siguiendo la formulación de Bayes. Este enfoque permite ir refinando de forma acumulativa el mapa conforme se reciben nuevas observaciones del sensor, reduciendo la incertidumbre en la estimación de los espacios libres y ocupados.


https://github.com/user-attachments/assets/d706e634-ef3e-46ae-8335-5cf944cf7b04


## Mejoras

Posteriormente, se observó que el algoritmo de navegación implementado no resultaba del todo óptimo, ya que presentaba dificultades para recorrer todas las zonas del trazado de manera eficiente. Por ello, se decidió modificar la implementación añadiendo un mayor número de estados a la máquina de estados, con el objetivo de que el robot pudiera realizar movimientos en forma de “eses” y mejorar así su capacidad para recorrer todas las zonas del trazado.

Sin embargo, ese algoritmo tampoco era del todo óptimo. Aunque recorriese más lugares del mapa, se ha añadido un parámetro extra para que avance un metro si se queda atascado y que gire 180 si está en una esquina para poder cambiar de dirección.


## Ejecución de la práctica

Para comprobar la acumulación de errores que puede tener la odometría, se prueba a ejecutar el código con las funciones `HAL.getOdom`, `HAL.getOdom2` y `HAL.getOdom3`.

### Odom

https://github.com/user-attachments/assets/7844a9fb-d637-40d4-a713-f6938ecf7f03

### Odom2

<img width="700" alt="Captura desde 2025-12-10 21-50-10" src="https://github.com/user-attachments/assets/a5cc0e70-a13b-4384-8b48-5b13db9cf943" />

### Odom3

<img width="700" alt="Captura desde 2025-12-10 22-08-05" src="https://github.com/user-attachments/assets/a391ef5d-2b3b-49d8-8557-d01432aeb496" />

## Conclusiones y reflexiones

El mapeado dio bastantes problemas al principio debido a un tiempo de respuesta muy bajo, lo que generaba mapas con mucho ruido. Aplicando la probabilidad de Bayes se solucionó de forma efectiva, integrando mejor las lecturas y reduciendo los errores.

En los mapas resultantes se puede apreciar claramente cómo se acumula el ruido de odometría: odom3 muestra más desviaciones, odom2 algo menos y odom normal se mantiene más estable. Esto evidencia cómo el enfoque probabilístico ayuda a corregir errores y generar mapas más precisos. Se puede apreciar muy bien en la forma en la que el robot mapea ya que los giros ya no son 90 grados en el mapa de la esquina superior izquierda.