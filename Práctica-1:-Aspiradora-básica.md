## Objetivo
Implementar la lógica de un algoritmo de navegación para programar una aspiradora autónoma, intentando limpiar el máximo espacio posible de la casa.

## Algoritmo implementado
Para la ejecución de esta práctica, se ha implementado una máquina de estados. En un primer momento, los estados utilizados fueron SPIRAL, TURN y FORWARD, para que comenzase haciendo espirales, en el momento que se choque con un objeto, cambiaría de estado a TURN para girar 90º y por último cambiaría de estado a FORWARD para poder avanzar en linea recta un metro. Después de esta ejecución volvería a cambiar de estado a SPIRAL y se repetiría el ciclo.

Al principio, se usó la función `HAL.getBumperData().state` para comprobar el estado del bumper cuando este detecta un obstáculo. Si el estado es igual que 1, significa que ha chocado y cambiaría de estado. Sin embargo, teniendo la función `HAL.getLaserData()`, tendríamos una ejecución más realista ya que en vez de chocar, buscaríamos estar a una distancia máxima muy pequeña para cambiar de estado. De esta forma no sufriríamos daños materiales ni en la aspiradora ni en la propia casa.

Como hay espacios pequeños en la casa donde la aspiradora cabe de manera muy justa, entonces girar directamente en el momento en el que esta se choca, no es lo más eficiente. Por ello, se añade un nuevo estado llamado BACKWARDS. Este estado irá entre SPIRAL y TURN, haciendo que en el momento de detectar un obstáculo a una distancia pequeña con el laser, la aspiradora se desplaza hacia atrás y posteriormente cambia de estado a TURN.

## Explicación máquina de estados
### SPIRAL
Este estado es el "principal" de nuestra máquina de estados. Consiste en una espiral concéntrica a la cual se le va a aumentando el radio poco a poco para que pueda cubrir un área más amplia de la casa. EL radio irá aumentando en función de la velocidad lineal y angular siguiendo esta fórmula: `r = v ⋅ ω`. Por lo tanto, para que el radio crezca, tendremos que aumentar la velocidad lineal, dejando fija la angular. Sin embargo, llega un punto en el que el robot va demasiado rápido, por lo que no sería ni estable ni eficiente. Es por ello, que he usado un factor de crecimiento pequeño y un radio inicial para seguir una fórmula distinta.

De esta forma, estaremos haciendo una espiral concéntrica hasta que la aspiradora choque, active el `Bumper` y así cambie de estado a BACKWARDS.

Además, aprovechando la información proporcionada por el láser, la espiral concéntrica solo se ejecutará si hay espacio suficiente, evitando así que choque constantemente con paredes y obstáculos.

### BACKWARDS y FORWARD
Existen dos estados en los que interviene únicamente la velocidad lineal: FORWARD y BACKWARDS. Cuando el sensor de impacto detecta una colisión, el robot activa el estado de retroceso con el fin de alejarse de la pared. A continuación, pasa al estado TURN y, de forma inmediata, retoma el estado de avance, durante el cual se desplaza hacia adelante durante un tiempo previamente determinado. Una vez transcurrido dicho intervalo, el robot cambia al estado de SPIRAL.

El control del movimiento se lleva a cabo principalmente mediante la función `HAL.setV()`, que permite establecer la velocidad lineal. El tiempo de desplazamiento se calcula en función de la distancia que se desea recorrer y de la velocidad configurada, ya sea positiva (avance) o negativa (retroceso).

En el caso de que el robot vuelva a colisionar antes de llegar al estado SPIRAL, la secuencia de retroceso, giro y avance se repite nuevamente, garantizando así que pueda corregir su trayectoria antes de continuar con el patrón de limpieza.

### TURN
Finalmente, se encuentra el estado TURN, cuya función es realizar un giro aleatorio entre los estados BACKWARDS y FORWARD, con el objetivo de modificar la dirección del recorrido del robot. Para implementar este comportamiento se contemplaron dos alternativas: la primera consistía en utilizar el valor de `yaw` como referencia para controlar el giro, mientras que la segunda se basaba en calcular el tiempo de ejecución mediante la función `time.time()`, empleándola a modo de cronómetro.

Se optó por esta última opción, ya que había sido utilizada previamente en los estados anteriores y permitía mantener coherencia en la forma de gestionar los cambios de movimiento.


https://github.com/user-attachments/assets/492f5ad3-b4dd-4230-b6e7-463496e09694


## Conclusiones
Dado que el robot aspiradora con el que trabajamos es de gama baja, contamos con pocos sensores para poder manejar su ruta de forma correcta, por eso, su algoritmo solo puede ser una máquina de estados sencilla. El estado SPIRAL es el que nos permite cubrir el máximo área de la casa, mientras que FORWARD y BACKWARDS nos permiten llegar a limpiar las esquinas y espacios más pequeños. Sin embargo, esto no es nada eficiente ya que ejecutará este algoritmo de forma infinita hasta limpiar la casa y como no está controlado por mapeo o por cámara, puede concluir en una sobrecarga de la batería o de otros componentes, dándole una menor esperanza de vida al robot.

Otra cosa a destacar es que se intentó proponer el mismo algoritmo cambiando las espirales concéntricas circulares, para hacerlas cuadradas. De esta froma, se cubriría aún más área y solucionaría el problema de no llegar a las esquinas. Este algoritmo sería más eficiente, aunque, nuevamente, al ser un robot de gama baja, con una máquina de estados simple y sensores básicos, no tendría la memoria ni la lógica para manejar esta información ni para ejecutar transiciones complejas, por lo que no podría seguir un patrón de espiral cuadrada y solo puede moverse en rutinas simples, como giros aleatorios, zig-zag o espirales circulares aproximadas.