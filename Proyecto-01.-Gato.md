# Juego del gato

El problema consiste en desarrollar un programa que funcione como jugador 1 (el primero en tirar siempre) en el juego del Gato. El usuario será en todos los casos el jugador 2 (el segundo en tirar y por lo tanto tendrá turnos pares).

El tablero es modelado con una matriz de 3 x 3.  Al tirar al inicio el jugador 1, podría tener un escenario como el siguiente.


| Escenario 1  | col 1   | col 2   | col 3   |
| ---- |  :----: |  :----: |  :----: | 
| fil 1| <b>X </b>|        |         |
| fil 2|         |         |         |
| fil 3|         |         |         |

Note que si el jugador 1 siempre tira primero se reduce el número de jugadas. Para facilitar el problema considere que siempre tirará en el mismo lugar la primera vez.
  

En este punto se deberá pedir al usuario que haga su tirada. Se pueden enumerar las casillas (1,2,3, ... 9) o pedirlas por coordenadas (filas-columnas, o X-Y, esa parte es libre). En este punto existen 8 posibles escenarios:


| Escenario 1,2  | col 1     | col 2      | col 3        |
| ---- |  :----:   |  :----:    |  :----:      | 
| fil 1| <b>X </b> | <b>O</b>   |              |
| fil 2|           |            |              |
| fil 3|           |            |              |

|   Escenario 1,3   | col 1     | col 2      | col 3        |
| ---- |  :----:   |  :----:    |  :----:      | 
| fil 1| <b>X </b> |            |    <b>O</b>  |
| fil 2|           |            |              |
| fil 3|           |            |              |


| Escenario 1,4     | col 1     | col 2      | col 3        |
| ---- |  :----:   |  :----:    |  :----:      | 
| fil 1| <b>X </b> |            |              |
| fil 2| <b>O</b>  |            |              |
| fil 3|           |            |              |


|  Escenario 1,5    | col 1     | col 2      | col 3        |
| ---- |  :----:   |  :----:    |  :----:      | 
| fil 1| <b>X </b> |            |              |
| fil 2|           |  <b>O</b>  |              |
| fil 3|           |            |              |


| Escenario 1,6     | col 1     | col 2      | col 3        |
| ---- |  :----:   |  :----:    |  :----:      | 
| fil 1| <b>X </b> |            |              |
| fil 2|           |            |  <b>O</b>    |
| fil 3|           |            |              |


| Escenario 1,7    | col 1     | col 2      | col 3        |
| ---- |  :----:   |  :----:    |  :----:      | 
| fil 1| <b>X </b> |            |              |
| fil 2|           |            |              |
| fil 3|  <b>O</b> |            |              |


| Escenario 1,8     | col 1     | col 2      | col 3        |
| ---- |  :----:   |  :----:    |  :----:      | 
| fil 1| <b>X </b> |            |              |
| fil 2|           |            |              |
| fil 3|           |    <b>O</b>|              |


| Escenario 1,9     | col 1     | col 2      | col 3        |
| ---- |  :----:   |  :----:    |  :----:      | 
| fil 1| <b>X </b> |            |              |
| fil 2|           |            |              |
| fil 3|           |            |  <b>O</b>    |

Supongamos que el usuario se decide por tirar según el <b>Escenario 1,5</b>, a lo que posiblemente como  estrategia del jugador 1 (el programa) se considere como mejor opción hacer la siguiente tirada:

|  Escenario 1,5,9    | col 1     | col 2      | col 3        |
| ---- |  :----:   |  :----:    |  :----:      | 
| fil 1| <b>X </b> |            |              |
| fil 2|           |  <b>O</b>  |              |
| fil 3|           |            |    <b>X </b> |


Si  como respuesta al <b>Escenario 1,5,9</b> el jugador 2 hace la siguiente tirada:

|  Escenario 1,5,9,3    | col 1     | col 2      | col 3   |
| ---- |  :----:   |  :----:    |  :----:      | 
| fil 1| <b>X </b> |            |     <b>O</b> |
| fil 2|           |  <b>O</b>  |              |
| fil 3|           |            |    <b>X </b> |

El jugador 1 deberá impedir que gane, por lo que deberá tirar en la fila 3, columna 1:

|  Escenario 1,5,9,3,7    | col 1     | col 2      | col 3   |
| ---- |  :----:   |  :----:    |  :----:      | 
| fil 1| <b>X </b> |            |     <b>O</b> |
| fil 2|           |  <b>O</b>  |              |
| fil 3|  <b>X </b>|            |    <b>X </b> |


Note que en este caso el jugador 2 aún tiene 4 posibles escenarios, en donde el programa deberá seguir validando todas las posibles tiradas del jugador 2.

Note que existen  8x6x4x2  posibles escenarios a validar. A este sencillo análisis se le llama <b> análisis de complejidad</b>, para esto existen cursos más avanzados donde se revisará a detalle.

***
En resumen, el programa deberá considerar:

* Manejo de matrices y funciones (se recomienda para abstraer los escenarios y las respuestas posibles)
* Lectura de las tiradas por parte del jugador 2 y responder a ellas por medio de la <i> inteligencia </i> introducida como respuesta a cada uno de sus escenarios.
* Mostrar las matrices en que se muestra el estado del juego en todo momento.
* Identificar los casos de empate y victoria en el juego.



