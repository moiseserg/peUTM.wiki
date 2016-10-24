# Condición simple

Evalúa una expresión lógica y ejecuta una acción (o grupo de acciones) si es cierta y no hace nada si es falsa.

![](https://github.com/moiseserg/peUTM/blob/master/images/ifSimple.jpg)

La estructura de una sentencia IF es la siguiente:
 
```C
if ( statement is TRUE )
     instruccion;
```

Este es un ejemplo simple de su uso:

```C
if ( 5 < 10 )
    printf( "Five is now less than ten, that's a big surprise" );
```
Note que en este caso, sólo estamos haciendo algo si la condición se cumple, en caso contrario, no se hace nada.

Es importante notar que si únicamente usamos una instrucción dentro del **if**, no se necesita encerrar entre llaves las instrucciones que se ejecutarán si la condición en verdadera. Enseguida un caso en que sí se requiere usar las llaves.

```C
if ( TRUE ) {
  //El cuerpo del if está entre las llaves
  instruccion01;
  instruccion02;
  . . . 
  instruccion0n;
}
```
Se recomienda usar siempre las llaves al menos para los principiantes.



# Condición  doble
Ejecuta una acción (o grupo de acciones) si la expresión es cierta y otra acción (o grupo) si es falsa


![](https://github.com/moiseserg/peUTM/blob/master/images/ifDoble.jpg)


Algunas veces tenemos que realizar un conjunto de acciones si la condición se cumple, pero en caso de que no se cumpla también se pueden ejecutar algunas otras tareas:
 
```C
if ( condición ) {
   // Ejecutar estas instrucciones si la condición genera verdadero
}
else {
   // Ejecutar estas instrucciones si la condición genera falso 
}
```

en otros casos puede ser necesario evaluar más de una condición permaneciendo siempre un caso en que no se cumpla ninguna de las condiciones anteriores, por ejemplo en que se pide la edad, y se evalúa la primer condición: que la edad sea menor que 100, la siguiente condición es que sea exactamente igual a 100 y el último caso usando else es lo que no se contempló en las condiciones anteriores, es decir que la edad sea mayor que 100:

```C
#include <stdio.h>	

int main()                            /* Most important part of the program!
*/
{
    int age;                          /* Need a variable... */
  
    printf( "Please enter your age" );  /* Asks for age */
    scanf( "%d", &age );                 /* The input is put in age */
    if ( age < 100 ) {                  /* If the age is less than 100 */
     printf ("You are pretty young!\n" ); /* Just to show you it works... */
  }
  else if ( age == 100 ) {            /* I use else just to show an example */ 
     printf( "You are old\n" );       
  }
  else {
    printf( "You are really old\n" );     /* Executed if no other statement is
    */
  }
  return 0;
}
```

## Condiciones más complejas usando operaciones booleanas

Los operadores booleanos permiten escribir condiciones más complejas. Por ejemplo:

```C
a >= 10 && a<=20  
```

es una condición que permite identificar si la variable a está en el rango de 10 a 20.
Los operadores booleanos regresan un valor de 0 si la condición no es cierta y 1 en caso contrario. En general, es posible combinar varias operaciones booleanas en una sola expresión.
 
```
!( 1 || 0 )           Respuesta: 0	
!( 1 || 1 && 0 )      Respuesta: 0 (AND tiene mayor precedencia que OR)
!( ( 1 || 0 ) && 0 )  Respuesta: 1 (Los paréntesis pueden ser útiles)
```

# Alternativa multiple
Evalúa una expresión que pueda tomar n valores (enteros, caracteres y lógicos pero nunca reales) y ejecuta una acción o grupo de acciones diferente en función del valor tomado por la expresión selectora.

![](https://github.com/moiseserg/peUTM/blob/master/images/switch.jpg)

Las expresiones **switch-case** se utilizan normalmente para sustituir una gran cantidad de expresiones **if-else**, los valores que pueden usarse son enteros o caracteres, nunca valores en punto flotante. 

La sintaxis es la siguiente:

```C
switch ( <variable> ) {
case un_valor:
   //código a ejecutar si  <variable> == un_valor
  break;
case algun_valor:
  //código a ejecutar si  <variable> == algun_valor
  break;
...
default:
  // código a ejecutar si  <variable> no es igual a alguno de los casos anteriores
  break;
}
```


Otro ejemplo

 ```C
int a = 10;
int b = 10;
int c = 20;

switch ( a ) {
case b:
  // Codigo b
  break;
case c:
  // Codigo c
  break;
default:
  // Codigo en caso que a no sea ni b, ni c
  break;
}
```

**default* es opcional pero se aconseja utilizarlo para detectar casos inesperados.
