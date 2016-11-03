# Funciones en C

Recordando que todo programa en C tiene como inicio la función`main()`,  se han realizado programas que únicamente tienen código dentro de esta función. Sin embargo, también se han visto ejemplos de funciones como `printf()` o `scanf()` de las que se ha indicado su funcionamiento, pero hasta el momento no se han visto detalles de su funcionamiento o cómo crear funciones similares. Así mismo, en este apartado se verá como crear funciones propias para cumplir con una característica fundamental más de la programación estructurada.

Considerando el siguiente ejemplo:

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
* Lista de parámetros encerrados en paréntesis:  en este caso los paréntesis al no tener una lista, no recibe parámetros.



