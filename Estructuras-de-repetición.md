# Ciclo Para (for)
Este ciclo es uno de los mas usados para repetir una secuencia de instrucciones, sobre todo cuando se conoce la cantidad exacta de veces que se quiere que se ejecute una instrucción simple o compuesta.

Su formato general es:
```C
for (inicialización; condición; incremento)
{ 
    instrucción(es) del cuerpo; 
    condiciones para terminación del ciclo;
}

```
En su forma simple la inicialización es una instrucción de asignación que carga la variable de control de ciclo con un valor inicial.

La condición es una expresión relacional que evalúa la variable de control de ciclo contra un valor final o de parada que determina cuando debe acabar el ciclo.

El incremento define la manera en que la variable de control de ciclo debe cambiar cada vez que el computador repite un ciclo. Se deben separar esos 3 argumentos con punto y coma (;) 


Ejemplo:
Este programa imprime los números de 0 a 4 usando el ciclo FOR en varias ocasiones, el objetivo es mostrar que un ciclo se puede escribir de diferentes maneras, inclusive en el último agregamos la instrucción IF para detectar cuándo terminar el ciclo.

```C
 #include <stdio.h>
 
 int main()
 {
     int i;
     printf("Uso del ciclo FOR");
     for (i =0 ; i<5 ; i++)
         printf("%d\n", i);
 
     i=0;
     for (; i<5 ; )
     { 
         printf("%d\n", i++);
     }
 
     for (i = 0; i<5 ; )
     { 
         printf("%d\n", i);
         i +=1;
     }
 
 
     i = 0;
     for (;  ; )
     { 
         if(i<5)
             printf("%d\n", i++);
         else
             break;
     }
 
 }
```


La instrucción *break* se usa para romper los ciclos, cuando se utiliza en ciclos anidados únicamente rompe el ciclo más interno en que se encuentra.



# Ciclo Mientras (while)

En este ciclo el cuerpo de instrucciones se ejecuta mientras una condición permanezca como verdadera en el momento en que la condición se convierte en falsa el ciclo termina.  Su formato general es :

```C
cargar o inicializar variable de condición;
while (condición)
{
    instrucciones del cuerpo;
    instrucción(es) para salir del ciclo;
}
```

Un error muy comun con el while, es poner un punto y coma  (;) después de la condición o del paréntesis que cierra, por ejemplo 

```C
while (i<4);
{
    printf("%d\n", i);
       i +=1;
}
```

siendo éste no un error de sintaxis sino de lógica. ¿Qué comportamiento tiene el código anterior?


El siguiente código tiene el mismo comportamiento que el ejemplo en que se usaba la instrucción **for**, 

```
 #include <stdio.h>
 
 int main()
 {
     int i;
     printf("Uso del ciclo WHILE");
 
     i=0;
     while ( i < 5 )
         printf("%d\n", i++);
     
     i=0;
     while( i < 5  )
     { 
         printf("%d\n", i);
         i +=1;
     }
 
     i = 0;
     while (1)
         if(i<5)
             printf("%d\n", i++);
         else
             break;
 
     i=-1;
     while ( ++i < 5 )
         printf("%d\n", i);
 
     return 0;   
 }

```

Note que al igual que en el **if** o el **for**, en el **while* si se escribe una sola instrucción como cuerpo de dichas instrucciones de control no son necesarias las llaves, pero en caso de haber más de una instrucción en dicho cuerpo deberán encerrarse entre las llaves. 

Es un error común de lógica (y difícil de encontrar) cuando no se ponen las llaves de manera adecuada. También es importante usar sangrías para el cuerpo de los ciclos ya que permite detectar errores y analizar el comportamiento de manera más fácil.


# Ciclo Hacer ... mientras (do-while)

Su diferencia básica con el ciclo while es que la prueba de condición es hecha al finalizar el ciclo, es decir las instrucciones se ejecutan cuando menos una vez porque primero ejecuta las instrucciones y al final evalúa la condición. También se le conoce por esta razón como ciclo de condición de salida.

Su formato general es :

```C
do 
{
   Instruccion(es) del cuerpo;
   condiciones de terminación del ciclo;
} while(condición);
```

A diferencia del FOR o del WHILE, esta instrucción **sí lleva punto y coma al final**.

El siguiente código tiene un comportamiento similar a los ejemplos anteriores  con el objetivo de mostrar que puede hacerse un código buscando un comportamiento pero usando cualquiera de las instrucciones de repetición indistintamente.

```C
 #include <stdio.h>
 
 int main()
 {
     int i;
     printf("Uso del ciclo  DO  ... WHILE\n");
 
     i=0;
     do
         printf("%d\n", i++);
     while ( i < 5 );
 
     i=0;
     do
     { 
         printf("%d\n", i);
         i +=1;
     }while(i<5);
 
     i = 0;
     do
         if(i<5)     //el if tiene una instrucción (no usa llaves)
             printf("%d\n", i++);
         else    //al igual que else y se toma para el 
             break;
     while (1);  // do ... while como si fuese una sola instrucción (tampoco las usa)
 
     i=0;
     do
         printf("%d\n", i);
     while ( ++i < 5 );
 
     i=0;
     do
         printf("%d\n", i);
     while ( i++ < 4 );
     
     return 0;   
 }
```

