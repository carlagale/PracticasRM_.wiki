## Objetivo

Desarrollar un algoritmo que permita a un robot explorar de forma autónoma un almacén mientras construye un mapa de ocupación a partir de un LIDAR, simulando un SLAM sencillo.

## Algoritmo
El estado del robot se guarda en un diccionario y la navegación se gestiona con una máquina de estados que realiza un barrido en zigzag (*lawn-mower*) para cubrir todo el entorno.

### Navegación

| Estado | Acción |
|---|---|
| `FORWARD` | Avanza recto a 0.5 m/s hasta detectar un obstáculo a menos de 1.5 m en el cono frontal (±17º). |
| `STOP` | Se detiene 0.4 s antes de girar para estabilizar la odometría. |
| `TURN` | Gira 90º con un control proporcional sobre el `yaw` de la odometría. |
| `SIDE` | Se desplaza lateralmente un carril de 6 m (o hasta donde pueda) para iniciar la siguiente pasada. |

Secuencia de una pasada: `FORWARD` → giro 90º → `SIDE` → giro 90º en el mismo sentido → `FORWARD` en sentido contrario. En la siguiente pasada se alterna el lado.

Casos especiales:
- Si hay pared en el desplazamiento lateral y no se ha avanzado al menos 0.5 m, el robot gira 180º e intenta el lado contrario.
- Si ambos lados están bloqueados, da la vuelta por el carril ya barrido.

Como los giros dependen de la odometría, nunca son exactamente de 90º y la trayectoria no forma rectángulos perfectos.

### Mapa de ocupación

El mapa guarda el **log-odds** de ocupación de cada celda y se actualiza con la regla de Bayes:

- Las celdas atravesadas por cada rayo suman evidencia de **libre** (p = 0.35).
- La celda donde termina el rayo suma evidencia de **ocupado** (p = 0.80), solo si el impacto está a menos de 3.5 m.
- Los valores se saturan en ±3 para que el mapa pueda corregirse con nuevas lecturas.
- Se actualiza cada 0.4 m recorridos o 8º de giro, y siempre al parar o terminar un giro.
- La actualización está vectorizada con NumPy y la transformación metros → píxeles se calibra con `WebGUI.poseToMap`.

Visualización: libre en blanco, ocupado en negro y desconocido en gris. También se imprime cada 10 s el porcentaje explorado.

## Comparación de odometrías

Se ejecuta el código con `HAL.getOdom`, `HAL.getOdom2` y `HAL.getOdom3` cambiando `ODOM_SOURCE`.

### Odom


https://github.com/user-attachments/assets/73322dca-130a-4ae9-a5bd-cfdcacc6b707



### Odom2


https://github.com/user-attachments/assets/096a6ccc-a271-456d-b685-2dbffa5dfa80



### Odom3

https://github.com/user-attachments/assets/0f13b689-cf24-4660-b539-8359ee999265


