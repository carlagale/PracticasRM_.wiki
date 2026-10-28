## Objetivo
Hacer que el coche de carreras termine el recorrido en el menor tiempo posible y sin chocarse con ningún obstáculo.

## Algoritmo implmentado
Usamos un VFF (Virtual Force Field) para navegar y esquivar los obstáculos que nos encontremos por el camino. Ya que el circuito es cerrado, la meta está en la misma posición que la salida. Por ello, hay varios puntos que son metas temporales para poder ir alcanzando cada una de ellas por tramos. 

Calculamos el vector resultante como la suma del vector atractivo y del vector repulsivo. El vector atractivo será el movimiento hacia adelante que guía al coche a la próxima meta temporal y el vector repulsivo será el que nos haga evitar los obstáculos para poder esquivarlos hasta llegar a la meta final.

<img width="400" alt="imagen" src="https://github.com/user-attachments/assets/23572823-453d-482b-a68b-c8f9f57d644c" />


La práctica se desarrolla de manera progresiva y por etapas, lo que facilita la comprensión y depuración del comportamiento del sistema. En la primera fase, el objetivo principal es que el robot sea capaz de dirigirse hacia la primera meta. Para ello, se calcula únicamente el vector atractivo, encargado de orientar el movimiento del vehículo hacia la posición objetivo.


### Etapa 1: Vector atractivo

### VFF
VFF (Virtual Force Field) es un método de navegación para robots donde la meta genera una fuerza atractiva que atrae al robot y los obstáculos generan fuerzas repulsivas que lo “empujan”, sumándose todas para guiar su movimiento evitando colisiones.


<img width="1307" height="566" alt="imagen" src="https://github.com/user-attachments/assets/0607ce06-9bb1-4bc0-a2a1-18b4310b16cd" />


Para la implementación del algoritmo, se emplea la función `WebGUI.getNextTarget()`, la cual permite obtener la posición de la siguiente meta. Este proceso se repite de forma iterativa dentro de un bucle hasta alcanzar la meta final. Paralelamente, se utiliza la función `HAL.getLaserData()` para obtener los datos del sensor láser. Esta información es fundamental, ya que permite detectar la presencia y posición de obstáculos en el entorno, lo que a su vez posibilita el cálculo del vector repulsivo en función de la distancia y orientación de dichos obstáculos con respecto al robot.

Durante esta etapa inicial se optó por utilizar valores bajos tanto en la velocidad lineal como en la velocidad angular, con el fin de mantener un desplazamiento controlado y evitar comportamientos erráticos. Asimismo, se decidió ignorar temporalmente el vector repulsivo, ya que el propósito de esta fase era realizar pruebas básicas de movimiento y verificar que el cálculo del vector atractivo y la respuesta del robot fueran correctos.


[Grabación de pantalla desde 2025-11-05 11-17-04.webm](https://github.com/user-attachments/assets/625d095e-21a1-47fd-8dc6-bb43bfd8bfd7)


Una vez comprobado el correcto funcionamiento del desplazamiento inicial, en fases posteriores se integrará el cálculo del vector repulsivo, lo que permitirá al robot evitar obstáculos de manera autónoma y optimizar su trayectoria hacia la meta final.

### Etapa 2: añadir vector repulsivo
Una vez implementado el algoritmo, se procedió a realizar diversas pruebas con los parámetros alpha y beta, los cuales ponderan los vectores atractivos y repulsivos para formar el vector resultante que guía el movimiento del robot. Este proceso de ajuste resultó algo laborioso, de manera similar a lo que ocurrió en la práctica anterior con los parámetros Kp y Kd. En ambos casos, el objetivo era encontrar un equilibrio adecuado: no queríamos que el robot se comportara de manera excesivamente temeraria, acercándose demasiado a los obstáculos, ni que fuera demasiado conservador, evitando avanzar con decisión hacia el objetivo.

Durante las pruebas, se observó que pequeñas variaciones en los valores de alpha y beta podían tener un impacto significativo en el comportamiento del robot, lo que requirió una fase de ajuste fino para lograr un desplazamiento estable y eficiente.

Además, para facilitar la consecución de los objetivos, se definió un rango de tolerancia alrededor de cada punto meta. De esta forma, el robot no necesita llegar exactamente a la coordenada específica, sino que basta con que pase dentro de un área cercana para considerar el objetivo como alcanzado. Esta medida ayuda a evitar oscilaciones innecesarias y mejora la fluidez del movimiento, permitiendo que el robot complete su recorrido de manera más natural y eficiente.

### Etapa 3

Una vez ajustados los parámetros alpha y beta y verificado el correcto funcionamiento de los vectores atractivos y repulsivos, se procede a la integración completa del sistema. En esta etapa, el objetivo principal es lograr que el robot se desplace de forma autónoma, fluida y eficiente por el entorno, evitando obstáculos y alcanzando cada una de las metas establecidas en la secuencia.

Durante esta fase, se realizaron diversas pruebas en entornos con diferentes niveles de complejidad desde escenarios despejados hasta circuitos con obstáculos distribuidos de manera irregular con el fin de observar la capacidad del algoritmo para adaptarse a distintas condiciones. Se analizaron especialmente el comportamiento en curvas cerradas, la estabilidad en zonas con múltiples obstáculos y la respuesta del sistema ante situaciones de bloqueo o caminos sin salida.

Las velocidades lineales y angulares se calcularon en función del vector resultante obtenido tras combinar las fuerzas atractivas y repulsivas, así como de la dirección de dicho vector. De esta forma, el movimiento del robot se ajusta dinámicamente según la orientación y la magnitud de la fuerza neta en cada instante. Además, se redujo el campo de visión del sensor para que los obstáculos frontales tuvieran mayor influencia que los laterales. Con ello, se evita que el robot genere una fuerza repulsiva excesiva hacia las paredes o límites del circuito, favoreciendo un desplazamiento más suave y centrado en el recorrido principal.

### Mejoras
Fue necesario ampliar el rango de tolerancia del objetivo superado, ya que algunos puntos meta se encontraban fuera de la pista y provocaban que el robot intentara alcanzarlos directamente, chocando de forma constante con las paredes. Con este cambio, se consiguió un desplazamiento más estable y una navegación más realista dentro del circuito.

## Ejecución de la práctica

Vídeo del coche de la práctica en el circuito simple:

https://github.com/user-attachments/assets/d338c16e-8ae1-4730-bfec-6da11a385c6a

## Conclusiones

La práctica ha resultado algo complicada, ya que algunos obstáculos estaban fuera del recorrido y fue necesario ajustar constantemente el parámetro de goal tolerance. El primer problema importante apareció al pasar del segundo objetivo (-6, -41) al tercero (-14, -31), donde el robot no hacía bien la curva y daba la vuelta, porque intentaba avanzar en línea recta y se encontraba con la pared. Esto se solucionó modificando la lógica del cálculo de los vectores: el vector atractivo se truncó a un valor máximo para no generar movimientos excesivos, y el vector repulsivo se ajustó para que el sensor láser solo detectase obstáculos frontales, evitando que bloquease toda la visión. Al final, el robot esquiva relativamente bien los obstáculos y completa el recorrido en un tiempo razonable.