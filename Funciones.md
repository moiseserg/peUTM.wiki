# Funciones en C

Recordando que todo programa en C tiene como inicio la función`main()`,  se han realizado programas que únicamente tienen código dentro de esta función. Sin embargo, también se han visto ejemplos de funciones como `printf()` o `scanf()` de las que se ha indicado su funcionamiento, pero hasta el momento no se han visto detalles de su funcionamiento o cómo crear funciones similares. 


En términos generales, una función se declara con la siguiente estructura

```C  
valorDeRetorno nombreDeLaFuncion(parametro1, parametro2, ... parametron){
    ///instrucciones
}
```

En este apartado se verá como crear funciones propias para cumplir con una característica fundamental más de la programación estructurada.  Considerando el siguiente ejemplo:

```C 
#include <stdio.h>

void hola(){
  printf("Hola funciones en C\n");
}

int main(){
  hola();
  return 0;
}
```

Analizando por partes, el siguiente fragmento de código tiene la declaración de la función **hola**


```C  
void hola(){
  printf("Hola funciones en C\n");
}
```

en donde podemos encontrar:
* El tipo de dato retornado por la función:  **void**  - que significa que no regresa valores.
* Nombre de la función: **hola** -  se sugiere que sea un nombre con información acerca de lo que hace la función y usando la notación camellCase; es decir,  todas las letras en minúsculas excepto la primer letra de cada paralabra intermedia como: holaMundo, calcularPrimos, sumaNumeros, etc.
* Lista de parámetros encerrados en paréntesis: **()**  - en este caso los paréntesis al  tener una lista vacía, no recibe parámetros.
* El cuerpo de la función - encerrada entre llaves. En este caso la instrucción `printf` que manda un mensaje a pantalla.



## Función que imprime una secuencia de números

La siguiente función recibe como parámetro un valor entero **n** e imprime la secuencia `1,2,3, ..., n`

```C
void imprimeSecuencia(int n){
  int i;
  for(i = 1 ; i <= n ;  i++)
     printf("%4d", i);
  printf("\n");
}
```


Si se desea llamar a esa función desde el `main()`, se tendría que escribir una llamada como la siguiente:

```C
int main(){
   imprimeSecuencia(5);
}
```

Generando como salida:

```
   1   2   3   4   5
```


Supongamos que se cambia la lógica, ahora se debe imprimir desde un valor inicial, hasta un valor final de 1 en 1. Entonces una función podría ser:

```C
void imprimeIniFin(int ini, int fin){
  int i;
  for(i = ini ; i <= fin ;  i++)
     printf("%4d", i);
  printf("\n");
}
```

Note que ahora se usan dos parámetros: `ini` y `fin`, éstos indican el inicio y final de la secuencia, una llamada desde el main sería:

```C
imprimeIniFin(5, 8);
```

generando la secuencia:
```
   5   6   7   8
```

Supongamos que se desea usar esta función de manera auxiliar para resolver el siguiente problema:

Dado como entrada un valor entero positivo n (n>0), imprima la secuencia según los siguientes ejemplos:



```
Dame un número  5
  1
  2  3
  4  5  6
  7  8  9 10
 11 12 13 14 15
```


```
Dame un número  9
  1
  2  3
  4  5  6
  7  8  9 10
 11 12 13 14 15
 16 17 18 19 20 21
 22 23 24 25 26 27 28
 29 30 31 32 33 34 35 36
 37 38 39 40 41 42 43 44 45
```


### Análisis del problema

Se propone analizar el problema identificando el primer y último valor en cada línea. Analizando el valor inicial:

```
1
2
4
7
11
16
22
29
37
```
Se aprecian las diferencias entre el primer y segundo valor como 1 (2-1 = 1), entre el segundo y tercero como 2 (4-2=2), entre el tercer y cuarto valor como 3 (7-4 = 3), ...

De manera análoga, las diferencias respectivas para los valores finales son:
* 3-1  = 2
* 6-3 = 3
* 10 -6 = 4
* 15-10 = 5
* etc.

Por lo que se puede escribir un ciclo de la siguiente manera:


int main(){
 	int i, j, n, incI, incJ;
 	scanf("%d", &n);

 	for( i=1, j= 1, incI=1, incJ=2; 
 		n>0; 
 		i+= incI, j+=incJ, incI++, incJ++, n--  )
 		imprimeIniFin(i, j);
}