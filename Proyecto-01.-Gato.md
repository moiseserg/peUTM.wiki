El problema consiste en desarrollar un programa que funcione como jugador 1 (el primero en tirar siempre) en el juego del Gato. El usuario será en todos los casos el jugador 2 (el segundo en tirar y por lo tanto tendrá turnos pares).

El tablero es modelado con una matriz de 3 x 3.  Al tirar al inicio el jugador 1, podría tener un escenario como el siguiente.

|      | col 1   | col 2   | col 3   |
| ---- |  :----: |  :----: |  :----: | 
| fil 1| <b>X </b>|        |         |
| fil 2|         |         |         |
| fil 3|         |         |         |

Note que si el jugador 1 siempre tira primero se reduce el número de jugadas. Para facilitar el problema considere que siempre tirará en el mismo lugar la primera vez.






