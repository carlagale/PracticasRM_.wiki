## Objetivo
El objetivo de esta práctica es implementar un algoritmo de navegación con la lógica de Gradient Path Planning, para que un coche pueda navegar a cualquier punto que el usuario le indique a partir de un mapa ya dado.

## Algoritmo implementado
La planificación de descenso por gradiente genera un campo de potencial partiendo desde la posición del destino, asignando inicialmente el valor 0 a esa celda. Los vecinos directos (arriba, abajo, izquierda, derecha) reciben el valor 1, y cada nuevo paso de propagación va sumando 1. De este modo, el campo se propaga como una onda que avanza por los espacios libres del mapa, sin atravesar los obstáculos, hasta llegar al punto de partida.

Cuando la onda alcanza un obstáculo, la propagación se detiene en esa dirección. Los obstáculos elevan el valor del campo en sus alrededores, incrementando artificialmente el potencial de las celdas vecinas para reducir la probabilidad de que el robot elija una trayectoria demasiado próxima a ellos. Así se consigue mantener distancia de seguridad sin engrosar físicamente los obstáculos.

<img width="617" height="195" alt="imagen" src="https://github.com/user-attachments/assets/605555c1-497c-44d0-b7b5-98b887eac31e" />


Una vez generado el campo completo, el robot navega siguiendo el gradiente descendente del potencial: se mueve hacia las celdas con valores menores, acercándose al destino y manteniéndose alejado de los obstáculos.

## Diseño del sistema
GPP encuentra el camino más corto como hace el algoritmo de búsqueda BFS, esquivando los obstáculos de la carretera. Con la función `WebGUI.showNumpy(numpy)` mostramos el GPP que representa los valores del campo en un rango de escala de grises de 0 a 255. Usamos un array de 400x400 para que tenga la misma resolución qeu el mapa. Luego con la función `WebGUI.showPath(array)` mostramos la ruta en el mapa.

Para asignar los pesos de las celdillas, se suma 1 a las adyacentes salvo en los casos de las celdillas más cercanas a los obstáculos. A estas celdillas, se les pone un peso extra para evitar que la ruta se planifique por ahí y así poder ir por el camino más seguro.

## Estrategia de navegación

### Mapa de costes
Comenzamos generando un mapa de costes (Cost Map) mediante un algoritmo de propagación de frente de onda (Wavefront), que visualizamos en pantalla con `WebGUI.showNumpy(costmap)`.

Este mapa calcula y almacena el coste acumulado mínimo para alcanzar el destino (Target) desde cualquier celda transitable del entorno. La expansión de la onda avanza desde el destino hacia el origen (la posición del robot), sumando costes de 1 para movimientos ortogonales y 1.4 para diagonales.

https://github.com/user-attachments/assets/37a19057-8e61-4f31-b39e-29629e4b4c3d

El proceso opera bajo el principio de Dijkstra, garantizando que cada celda registra solo el camino más corto. La propagación se detiene con precisión en el momento en que la onda alcanza y procesa la celda que corresponde a la ubicación del robot.

### Penalización por cercania a obstáculos

El siguiente paso es incorporar una penalización de coste a las celdas adyacentes a los obstáculos. Esto se hace para fomentar que el robot se mantenga alejado de las paredes y así asegurar una ruta más segura.

Para implementar esta penalización, examinamos el valor de color del mapa en las coordenadas de cada celda, que oscila entre 0 y 255. A este valor base le sumaremos un término de penalización que debe ser ajustado mediante pruebas para obtener el valor más adecuado y así hacer que la ruta sea lo mas segura y navegable posible para el robot.


https://github.com/user-attachments/assets/9f073fbf-3ab4-4918-b67d-fb52919069f2

Este video es solo un ejemplo del resultado del mapa con las penalizaciones. El valor de la penalización o del rango de celdillas a las que se le aplica esta penalización de coste puede cambiar en función de como veamos que navega el coche a lo largo de la realización de la práctica.

### Planificación de ruta

Una vez hemos integrado la penalización extra en el mapa de costes, el siguiente paso es calcular la "ruta" que guiará al vehículo desde el origen hasta el destino. En realidad, no calculamos una ruta como tal, ya que en GPP la ruta se utiliza como un recurso dentro del sistema. Esto significa que no se genera dinámicamente en función de parámetros como distancia o tiempo, sino que se gestiona como un elemento predefinido que forma parte de la configuración del proceso. Por lo general, la ruta se asocia a un conjunto de recursos, reglas y restricciones que permiten optimizar la ejecución de las operaciones, pero no implica un cálculo en tiempo real como ocurre en sistemas de planificación de transporte.

Este paso es crucial para la navegación autónoma. El objetivo es que el coche escoja el camino más corto basado en el mapa de costes y penalización calculados previamente. Al utilizar este mapa de costes "inflado", el algoritmo de planificación de ruta evitará automáticamente las proximidades de los obstáculos, garantizando así un camino que es tanto eficiente en distancia como seguro en su trayectoria.

https://github.com/user-attachments/assets/a2ca8807-08be-47b4-bdd0-fc3863004096


### Navegación hacia el destino

Lo primero es asegurarnos que el destino no es un obstáculo y para ello cogemos el color de la celda seleccionada y vemos si es 0 para saber si es un obstáculo o no.

https://github.com/user-attachments/assets/de4e10f1-1c20-42da-809a-d2f7aba7da3d

Como se puede apreciar en el vídeo, la ruta no se selecciona y no se empieza a planificar sobre ella a menos que sea un destino navegable. 

Para poder ejecutar la ruta que hemos calculado, hay que volver a convertir las coordenadas. La ruta está definida en coordenadas de grid pero nuestro sistema de navegación requiere coordenadas del mundo real (en metros). El problema es que, aunque al principio pasamos las coordenadas del mundo al grid usando la función `WebGUI.rowColumn(vector)`, no contábamos con una función inversa para revertir este proceso. Por lo tanto, tuvimos que implementar esta conversión manualmente.

Para ello, creamos una función cuyo propósito es mapear nuestro grid de 400x400 celdas (cuyo centro geométrico es [200, 200]) al mapa del mundo, que mide 500x500 metros y está centrado en el origen (0.0, 0.0). La función lo consigue de la siguiente manera:

1. Calcula el grid_extent. Esta es la mitad del tamaño total del mapa en metros (en este caso, 250 metros), que representa la distancia desde el centro del mundo (0.0) hasta su borde.

2. Para obtener las coordenadas x e y del mundo, multiplica el índice de la columna (col) y la fila (row) por el cell_size (el tamaño de cada celda, 1.25m).

3. Resta el grid_extent calculado en el primer paso.

Teniendo ya la "ruta" con al que podemos trabajar, se calculan calculan diferentes parámetros de una celda junto con la siguiente. Medimos el ángulo de diferencia para saber la velocidad angular y la distancia para poder calcular la velocidad lineal.

Esta es una representaación de la navegación del coche a cámara rápida:

https://github.com/user-attachments/assets/3fefadb3-1e7e-40ee-87c9-50030633a856

Es reactivo, de manera que, si se selecciona otro destino antes de que el coche llegue al destino inicial, reacalcula la ruta para poder llegar al nuevo destino.


https://github.com/user-attachments/assets/a729b4d1-48b8-4858-8f46-f9df2f14678c


## Conclusiones y reflexiones

El desarrollo se encontró con un obstáculo inesperado y muy problemático. Inicialmente, pensaba que el código estaba casi terminado, pero al hacer las pruebas me di cuenta de que las coordenadas estaban invertidas. El mapa tenía unas dimensiones de 500 metros por 500 metros, con su centro definido en el origen (0,0). Sin embargo, al seleccionar un punto objetivo que lógicamente debería ser (0, 250), el sistema lo interpretaba como (250,0).

Afortunadamente, pude reutilizar la lógica central de mi algoritmo de GPP, lo que ahorró una cantidad significativa de tiempo y me permitió corregir el error sin tener que empezar toda la practica desde cero. Aún así, fue complicado ya que como en ocasiones se devolvía la coordenada y antes que la x y ademas el coche empezada en -pi/2 en vez de en 0 rad, me llevó un tiempo descifrar los sistemas de coordenadas de cada cosa y así evitar comportamientos extraños en el robot. 

A esto se sumó la dificultad de ajustar la penalización extra aplicada a las celdas adyacentes a los obstáculos. Si la penalización era demasiado pequeña, el robot oscilaba demasiado al bordear los obstáculos, haciendo que "rebotase" contra las paredes, lo que resultaba en rutas ineficientes. Por otro lado, si la penalización era demasiado grande, el algoritmo ni siquiera podía reconocer la celda objetivo, porque la interpretaba como un obstáculo en sí misma o como parte de la región intransitable.