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

Supongamos que el usuario decide por tirar según el <b>escenario 1,4</b>, a lo que posiblemente como en la estrategia del jugador 1 se considere como mejor opción hacer la siguiente tirada como respuesta el <i>Escenario 1,5,9</i> :



|  Escenario 1,5,9    | col 1     | col 2      | col 3        |
| ---- |  :----:   |  :----:    |  :----:      | 
| fil 1| <b>X </b> |            |              |
| fil 2|           |  <b>O</b>  |              |
| fil 3|           |            |    <b>X </b> |




