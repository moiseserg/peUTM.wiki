# Condición simple

Evalúa una expresión lógica y ejecuta una acción (o grupo de acciones) si es cierta y no hace nada si es falsa.

![](https://sites.google.com/site/peutm2012/control/selectivas/ifSimple.jpg?attredirects=0)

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
