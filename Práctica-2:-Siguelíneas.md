## Objetivo
Desarrollar un algoritmo de seguimiento de línea para un monoplaza de Fórmula 1 capaz de completar el circuito en el menor tiempo posible, manteniendo la estabilidad y evitando salidas de pista a altas velocidades.

## Procesamiento de imagen
El primer paso consistió en aislar de forma fiable la trayectoria. Para evitar que las sombras o los cambios de luz afectaran a la detección, se descartó el espacio BGR en favor de HSV, combinando dos rangos de umbrales para capturar los extremos del tono rojo. A esta máscara se le aplicó un desenfoque gaussiano previo y operaciones morfológicas de dilatación y erosión para eliminar ruido y obtener una línea limpia.

Más allá del filtrado, una decisión clave de diseño fue la región de interés (ROI). En lugar de procesar la zona inmediatamente pegada al morro del coche, se recortó una franja en la mitad superior de la imagen (entre el 28% y el 58% de su altura). Esta "mirada lejana" permite al vehículo anticipar la llegada de las curvas, calculando el centroide con los momentos de la imagen con el tiempo suficiente para frenar y colocar la dirección antes de entrar en el vértice.


<img src="https://github.com/user-attachments/assets/40ab5c08-06c9-4f04-a7a4-6dd1ccb3da66" width="600">

## Controlador
### Controlador P
El guiado comenzó con un controlador puramente proporcional (P) a baja velocidad (3 m/s). Aunque completaba el circuito, tardaba alrededor de 5 minutos.

<img src="https://github.com/user-attachments/assets/f03bdb39-88b5-4802-b884-54a09f6f07cb" width="600">

Al intentar acelerar, el coche entraba en resonancia y se salía de pista debido a que el término P reacciona únicamente al error presente, sin amortiguar la inercia ni anticiparse a los cambios bruscos.

## Controlador PD
Para corregirlo, se adoptó un controlador PD, descartando el termino integral ya que en este tipo de dirección introduce retraso y saturación no deseada.

El término derivativo redujo el tiempo de vuelta casi a la mitad al frenar las oscilaciones. Además, para evitar que el ruido puntual en la detección del centroide provocara sacudidas violentas en el volante a alta velocidad, se incorporó un filtro paso bajo exponencial que suaviza la señal de error antes de calcular la corrección.

## Gestión de curvas
Al elevar el ritmo de competición surgió un nuevo conflicto: los parámetros que estabilizaban el coche a fondo en las rectas causaban subviraje en los giros cerrados, mientras que unos ajustes agresivos para curva volvían el coche inestable a máxima velocidad.

- En rectas, cuando la distribución de píxeles es equilibrada, el sistema aplica ganancias moderadas y exprime la velocidad punta por encima de los 50 km/h.
- En curvas, al detectar una asimetría marcada de píxeles, se conmutan las constantes $Kp$ y $Kd$ a valores más reactivos, ampliando el rango de giro angular permitido.
- Frenada dinámica y rescate: La velocidad lineal se reduce automáticamente en función del ángulo de dirección demandado, asegurando una entrada en curva controlada. Si la línea llega a perderse por completo en un viraje cerrado, el coche frena en seco y rota hacia el último lado donde vio el centroide hasta reenganchar la trazada.

## Resultados
Gracias a la combinación de la mirada anticipada, el filtrado de error y el control adaptativo, el vehículo logró completar vueltas consistentes rodando al límite de adherencia. Al analizar las grabaciones, el RTF del simulador osciló entre 0.3 y 0.5 debido a la carga de procesamiento, lo que sitúa el tiempo de vuelta real estimado en una horquilla de entre 40 y 60 segundos.

https://github.com/user-attachments/assets/21dce947-a1e8-408b-86fb-d43e81c4532e

Otros circuitos

https://github.com/user-attachments/assets/6371b848-103d-44a9-b32f-e2b604844669


La mayor dificultad no residió en la arquitectura del código, sino en el ajuste de prueba y error de las constantes frente a las caídas de fotogramas del entorno de simulación.
