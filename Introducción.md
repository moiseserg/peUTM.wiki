# Introducción

El lenguaje de programación C fue creado por Dennis Ritchie entre 1969 y 1973 cuando trabajaba en Bell Laboratories de AT&T junto con Ken Thompson en el diseño del sistema operativo UNIX. C fue creado para poder escribir dicho sistema operativo en un lenguaje de alto nivel, independiente del hardware donde se ejecutara.


Contar con un lenguaje de alto nivel permitió el avance de los sistemas operativos, ya que el mismo código podía ser utilizado en las distintas plataformas, propiciando la reutilización de código y reduciendo los tiempos de desarrollo. Así es que los sistemas operativos basados en UNIX, el sistema BSD, el sistema GNU/Linux y muchos otros fueron desarrollados en C.

Además, con el paso del tiempo se han desarrollado cientos de bibliotecas que permiten a los programadores de C utilizar el código desarrollado por otros para la realización de tareas comunes. Esto, a su vez, ha propiciado el desarrollo de aplicaciones en lenguaje C (Fuente: [wikipedia](https://es.wikibooks.org/wiki/Programaci%C3%B3n_en_C/Historia_de_C) ).

Tabla de contenido

* [Estructura general de un programa en C](#estructura-general-de-un-programa-en-c)
* [Proceso de compilación](#proceso-de-compilaci%C3%B3n)
* [Tipos de datos](#tipos-de-datos)
* [Entrada / salida en C](#entrada--salida-en-c)
* [Operadores](#operadores)

## Estructura general de un programa en C

El siguiente código manda el mensaje **Hola mundo** a pantalla al ser ejecutado.

```C
#include <stdio.h>
int main(){
  printf("Hola mundo\n");
  return 0;
}
```


* Inclusión de bibliotecas: se realiza usando el comando **#include ** y el nombre de la librería. En este caso en particular se invoca a *stdio.h*, que significa  *standard input output*. 
*stdio.h* Tiene funciones que permiten mostrar información hacia los dispositivos de salida y para leer información desde dispositivos de entrada (pantalla y teclado, como los más comunes).

```C
#include <stdio.h>
```

* Función principal: todos los programas inician en la función **main**, y a partir de esta función se pueden invocar a más funciones de ser necesario. Todos los programas en C deben tener esta función.

```C
int main(){
  return 0;
}
```
todas las funciones regresan un dato o en caso de no hacerlo se especifica mediante la palabra reservada **void**. El tipo de dato que regresa **main** en el ejemplo es **int**. La función puede recibir parámetros que deben ser definidos en los paréntesis; y el código inicia después de las llaves que abren ({) y termina con las llaves que cierran (}).

* Valor de retorno:
En el código aparece la instrucción  **return 0;*, que indica que se devuelve al sistema operativo un estado de éxito, o que el programa se ejecutó exitosamente. 


### Detalles importantes al momento de escribir su código
* Después de cada instrucción debe escribir ; (punto y coma).
* La indentación es importante para la lectura de los códigos,  sin embargo el compilador la ignora.
* El lenguaje C es sensible a letras mayúsculas y minúsculas. Es diferente escribir **int main** a escribir **Int Main**
* Las cadenas de texto se encierran en dobles comillas "
* Al momento de terminar, los programas deben regresar un valor al sistema operativo. Un valor de 0, indica éxito.


# Proceso de compilación


* Compilación para generar desde el código fuente (*hola.c*) el archivo objeto (*hola.o*) se compila con la opción *-c*, 

```
$ g++ -c hola.c
```

* y comprobamos la lista de archivos que hay dentro de la carpeta, el archivo objeto *hola.o* debe estar en la carpeta actual si no se generaron errores.

```
$ ls 
hola.c  hola.o
```

* A partir del archivo objeto, se crea el ejecutable
```
$ g++ hola.o -o hola
$ ls 
hola  hola.c  hola.o
```
* Para ejecutar el archivo, se escribe el nombre del archivo ejecutable antecedido por ./

```
$ ./hola
hello, world
```


Los pasos de compilación anteriores pueden hacerse en uno solo:
```
$ g++ hola.c -o hola
```

de la misma forma, se genera el archivo ejecutable **hola**

```
$ ./hola
hello, world
```



## Tipos de datos

Las variables en C son definidas según alguno de los tipos de datos disponibles en C. Los tipos de datos primitivos (existentes en el lenguaje) son los tipos enteros, caracteres y de punto flotante. 

A partir de estos tipos de datos se pueden crear tipos más complejos, pero este es un tema que se abarcará al final del curso.

A continuación se listan  los más comúnmente usados: 
### Tipos enteros
|Tipo	| Tamaño en bytes | Rango de valores |
| ----- | ------ | ------- | 
| char	       | 1 byte	  |-128 to 127  | 
| unsigned char| 1 byte	  |0  a 255| 
| signed char  | 1 byte   |-128 a 127| 
| int	       |  4 bytes | -2,147,483,648 a 2,147,483,647| 
| unsigned int | 4 bytes  | 0 a 4,294,967,295| 
| long long  int| 	8 bytes	|  –9,223,372,036,854,775,808 a 9,223,372,036,854,775,807 |
| unsigned long long int | 	8 bytes	|  0 a 18,446,744,073,709,551,615 |



### Tipos de punto flotante 
|Tipo	| Tamaño en bytes | Rango de valores / precisión |
| ----- | ------ | ------- | 
|float	|4 bytes |	1.2E-38 a 3.4E+38	6 posiciones decimales|
|double	|8 bytes	|2.3E-308 a 1.7E+308	15 posiciones decimales|
|long double |	10 bytes| 	3.4E-4932 a 1.1E+4932	19 posiciones decimales |


### Variables e identificadores
Las variables se utilizan para almacenar datos de algún tipo que "varían" durante la ejecución del programa. Los nombres de las variables deben cumplir con las siguiente reglas:
* Las variables deben ser declaradas inmediatamente después de la  { (llave que abre alguna región de código).
* Los caracteres para formar los nombres de las variables son las letras del alfabeto inglés, dígitos y el guión * bajo, con la restricción de que ningún nombre puede empezar con un dígito.
* Se puede utilizar como máximo 31 caracteres para los nombres, en caso de haber más, se ignorarán.



## Entrada / salida en C

### Salida
Muestra el mensaje **Mensaje a imprmir** en pantalla

```C
printf("Mensaje a imprimir");
```


Es importante notar que:
* El mensaje a imprimir debe ir entre dobles comillas **"**
* Después de cada printf debe haber un punto y coma **;**.




Se pueden usar caracteres especiales como:

| Secuencia | Hex | Significado|
| ------------- |:-------------:| ----- |
| <tt>\b</tt> | 08 | Retroceso|
| <tt>\f</tt> | 0C | Formfeed |
| <tt>\n</tt> | 0A | Nueva línea|
| <tt>\r</tt> | 0D | Retorno de carro |
| <tt>\t</tt> | 09 | Tabulación horizontal|
| <tt>\v</tt> | 0B | Tabulación vertical |
| <tt>\\\\</tt> | 5C | Backslash |
| <tt>\\'</tt> | 27 | Apóstrofe o comilla simple|
| <tt>\\"</tt> | 22 | Doble comilla |


Por ejemplo el siguiente código
```C
printf("Mensaje a \n imprimir");
```

Genera un mensaje con el texto con un salto de línea después de la palabra **a**. Note que el salto de  línea se colocó antes de la palabra imprimir, antecedida con un espacio, por lo que se generará la siguiente salida.
 
```
Mensaje a
 imprimir

```


### Entrada 

La función *scanf* regresa en un entero el número de datos de entrada leídos, que puede ser menor que la cantidad de parámetros recibidos por referencia (incuso 0), en el caso de un error de asignación. 
Si un error de entrada ocurre antes de cualquier conversión, la función *fscanf* retorna la constante EOF.

Los datos que se deben leer son recibidos en dos partes:
* En una cadena de caracteres, se indica con los especificadores de formato los tipos y el formato de los datos a capturar.
* Después de cerrar la cadena, se listan en el mismo orden en que aparecen en la cadena de caracteres indicada en el punto anterior la dirección de todas las variables que deberán leerse. Por ejemplo:

```C
#include <stdio.h>
  int main() {
      int a;
      printf ("a ?");
      scanf("%i",&a);
      printf ("El valor de a es %i\n",a);
      return 0;
  }
```

Para la instrucción *scanf*, 
* La cadena de caracteres *"%i"*, indica que se leerá un valor entero.
* *&a* indica la dirección de memoria donde se escribirán los datos que se leerán. *&* permite obtener la dirección de memoria de la variable.

En la ejecución del programa, si se introduce el valor 5, produce como salida el mensaje *El valor de a es 5*:

```
a ? 5
El valor de a es 5
```

## Especificadores de formato

Una tabla y ejemplos de este apartado pueden consultarse en  [Referencia printf](http://www.cplusplus.com/reference/cstdio/printf/). 

|Especificador|	Tipo de dato | 	Ejemplo de respuesta |
| :-------:| ------------- | ----------------: |
|%d o %i |Entero con signo (int)	|392|
|%u	|Entero sin signo  (unsigned int) 	|7235|
|%o	|Octal sin signo   (int)	| 610|
|%x	|Entero en hexadecimal sin signo  (int) |	7fa|
|%X	|Entero en hexadecimal sin signo (letras en mayúsculas) (int)	|7FA|
|%f	|Valor en punto decimal, minúscula (float)	 |392.65|
|%F	|Valor en punto decimal, mayúscula (float)	|392.65|
|%lf	|Valor en punto decimal, mayúscula (double)	|392.65|
|%e	|Notación científica (mantissa/exponent), *e* minúscula	|3.9265e+2|
|%E	|Notación científica (mantissa/exponent), *E* mayúscula	|3.9265E+2|
|%g	|Usar la representación más corta entre: %e or %f	|392.65|
|%G	|Usar la representación más corta entre: %E or %F	|392.65|
|%a	|Hexadecimal en punto flotante, lowercase |	-0xc.90fep-2|
|%A	|Hexadecimal en punto flotante, uppercase | 	-0XC.90FEP-2|
|%c	|Caracter	| a|
|%s	|Cadena de caracteres	|sample|
|%p	|Apuntador a una dirección	|0xb8000000|
|%%	| Dos % mostrarán en pantalla un único  %  |%|



### Ejemplo con E/S

En el siguiente ejemplo, se muestra la lectura de 3 variables (a,b,c) y se usan los especificadores para 
mostrar los valores de diferente manera.
```C
#include <stdio.h>

int main(){
	int a,b,c;

	printf("Valor de a? ");
	scanf("%d", &a);
	printf("Valor de b y c? ");
	scanf("%d%d", &b, &c);

	printf("Valor de a = %d (base 10)\n", a);
	printf("Valor de b = %d (base 10) = %x (hex)\n", b, b);
	printf("Valor de c = %d (base 10) = %o (oct)\n", c,c );

	printf("Mismos valores pero en bloques con alineación izq y der\n");
	printf("Valor de a = %5d (base 10)\n", a);
	printf("Valor de b = %-5d (base 10) = %x (hex)\n", b, b);
	printf("Valor de c = %5d (base 10) = %o (oct)\n", c,c );

	return 0;
}
```

La salida generada al ingresar los valores: 250, 350 y 900, es:

```
Valor de a? 250
Valor de b y c? 350 900
Valor de a = 250 (base 10)
Valor de b = 350 (base 10) = 15e (hex)
Valor de c = 900 (base 10) = 1604 (oct)
Mismos valores pero en bloques con alineación izq y der
Valor de a =   250 (base 10)
Valor de b = 350   (base 10) = 15e (hex)
Valor de c =   900 (base 10) = 1604 (oct)

```

## Operadores

Los operadores son los símbolos que indican a la computadora la  ejecución de ciertas operaciones matemáticas o lógicas. Una expresión matemática o lógica se forma generalmente con la ayuda de un operador.

### Operador de asignación.

El operador de asignación permite establecer un valor a una variable, la operación de asignación se ejecuta con el operador **=**.

```C
 Variable = expresion;
```

Donde expresión puede ser un valor constante o una expresión aritmético-lógica. Algunos ejemplos son:


```C
 X = 5;
 X = 5+a*b;
```



### Operadores aritméticos
Para los siguientes ejemplos, se asume que A = 5, B = 3 (ambos enteros). Los paréntesis tienen las más alta prioridad y sirven para agrupar las operaciones a realizar. Enseguida, los operadores de más alta prioridad son: %, / y *, los de menor prioridad son: + y -.


|Operador | 	Descripción | 	Ejemplo | Respuesta |
| :-------:| --------- | ---------: |   -------------: |
| %  |Módulo o residuo	|  x = A%B; |  x = 2 |
| /  |División	|  x = A / B; |  x = 1 |
| *  |Producto	|  x = A * B; |  x = 15 |
| -  |Resta	|  x = A - B; |  x = 2 |
| +  |Suma	|  x = A + B; |  x = 8 |


Ejemplos de operaciones combinadas

| Operación | Resultado |
| :-----: | -----: |
| x = 3*(A+B) | x = 24 |
| x = 3*A+B | x = 18 |
| x = A+B*(A+2) | x = 26 |
| x = A+B*A+2 | x = 22 |

### Precedencia de los operadores aritméticos

| Operación | Explicación |
| :-----: | :----- |
| ()    | Se evalúan al inicio, si los paréntesis están anidados, se evalúan primero los que están en un nivel más interno. En caso de que hayan varios en el mismo nivel se evalúan de izquierda a derecha. |
| * / % | Son los siguientes en ser evaluados, si hay varias operaciones se evalúan de izquierda a derecha. |
| + - | Son los últimos en ser evaluados, si hay varias operaciones se evalúan de izquierda a derecha. |

La siguiente imagen muestra una expresión aritmética, el orden en que se evaluará la expresión está indicado por los valores en los círculos.

![precedencia](https://github.com/moiseserg/peUTM/blob/master/images/evalua01.png)

Suponiendo la expresión siguiente, 
![precedencia](https://github.com/moiseserg/peUTM/blob/master/images/evalua02.png)

el orden de evaluación de las expresiones se muestra en los círculos, así mismo para $a = 2$ , $b = 3$ , $c = 7$ and $x = 5$, la siguiente figura muestra los detalles de la evaluación:

![precedencia](https://github.com/moiseserg/peUTM/blob/master/images/evalua03.png)


### Operadores de post-incremento, pre-incremento, pos-tdecremento y pre-decremento.

| Operador| Descripción | 
| :---: | :----- |
| A++ | Post-incremento: si se usa en una expresión, la variable se reemplaza por el valor actual, pero al terminar la expresión, se incrementa el valor. |
| ++A | Pre-incremento: si se usa en una expresión, la variable se reemplaza por el valor actual incrementado en 1, es decir se cambia el valor antes de su uso. |
| A-- | Post-decremento |
| --A | Pre-decremento |


El siguiente ejemplo muestra el uso de estos operadores

```C
#include <stdio.h>

int main(){


	int a=3,b=8;

	printf("Post-incremento\n");
	printf("a= %d  b= %d\n", a++, b++ );
	printf("Variables una instrucción después del Post-incremento\n");
	printf("a= %d  b= %d\n", a, b );

	a=3,b=8;
	printf("\nPre-incremento y Post-incremento \n");
	printf("a= %d  b= %d\n", ++a, b++ );
	printf("Variables una instrucción después del Pre y Post-incremento\n");
	printf("a= %d  b= %d\n", a, b );

	return 0;
}

```

En el primer bloque de código, los valores de **a** y **b** cambian hasta el segundo printf. Por lo que se muestran los valores 3 y 8 en el primero;  y, 4 y 9 en  el segundo *printf*.

En el segundo bloque note que el valor de **a** cambia desde el primer uso; **b** en cambio, cambia hasta el segundo uso en el *printf*.

``` 
Post-incremento
a= 3  b= 8
Variables una instrucción después del Post-incremento
a= 4  b= 9

Pre-incremento y Post-incremento 
a= 4  b= 8
Variables una instrucción después del Pre y Post-incremento
a= 4  b= 9
```

### Operadores relacionales

Los operadores relacionales generan como resultado un valor **1** (verdadero) o **0** (falso). Los operadores relacionales en C, se muestran en la siguiente tabla:

|Operador | Descripción  |Ejemplo|Resultado|
| ---- | ---- |  ---- | ---- |
| < | Menor que | 5 < 7 |  1 |
| > | Mayor que | 5 > 7 | 0 |
| <= | Menor o igual  que | 15 <= 7 |  0 |
| >= | Mayor o igual  que | 5 >= 5 | 1 |
| != | Diferente | 5 != 7 |  1 |
| == | Igual | 5 == 7 | 0 |

El resultado de una operación de comparación también se puede asignar a una variable, por ejemplo, asumiendo que **A = 4** y **B = 9**:

```C
x = A<B;
y = A>=B;
```
el valor en **x** sería 1, y el valor en **y** quedaría como 0.



### Operadores lógicos

Los operadores lógicos se usan cuando más de una condición debe ser probada y basada en sus resultados se puede tomar la decisión de realizar o no alguna secuencia de operaciones. 

Las tablas de verdad de los operadores son:

| A |  B  | A AND B  | A OR B |  NOT A |
| ---- | ---- |  ---- | ---- | ---- | 
| 0 | 0  |  0 | 0  | 1 |
| 0 | 1  |  0 | 1  | 1 |
| 1 | 0  |  0 | 1  | 0 |
| 1 | 1  |  1 | 1  | 0 |



Existen tres operadores lógicos en C, se listan a continuación de mayor a menor precedencia. En los ejemplos, asumir  que **A = 4** y **B = 9**


|Operador | Descripción  |Ejemplo|Resultado|
| :----: | :---- |  :----: | :----: |
| !  | Negación | !(A>B) |  1 |
| && | AND lógico | (A==4) && B<=6 | 1 |
| \|\| | OR lógico | (A==5) \|\| B<=6  | 1 |


### Operador ternario 

El operador ternario o condicional tiene la siguiente sintaxis:

```C
expression1 ? expression2 : expression3 ;
```
Que puede ser usada como sustituto de la sentencia de control **if** (a revisar en próximas secciones).  

```C
int a=2,b=8, x;

//Se asigna a x el valor mayor entre a y b
x = a>b ? a: b;

//Si a*a es menor que b, a x se le asigna 1, en caso contrario 0
x = a*a>b ? 1: 0;

//Este ejemplo particular puede escribirse también sin el operador ternario como:
x = a*a>b;

```


La primer expresión generalmente es lógica, después del operador **?** se escribe el código que se ejecutará si la *expression1* es verdadera; y finalmente, después del operador **:** lo que se ejecutará si la *expression1* es falsa.


### operadores a nivel de bits


| Operador| Descripción| Ejemplo | Resultado |
| :----: | :---- |  :----: | :----: |
| & |  AND  a nivel de bits  |  5 & 6  |  4  |   
| \| |  OR  a nivel de bits  |  5 \| 6  |  7  |   
| ^ |  XOR  a nivel de bits  |  5 ^ 6  | 3   |   
| >> |  Desplazamiento en bits a la derecha  |  5 >>  1 | 2  |   
| << |  Desplazamiento en bits a la izquierda  |  5 << 1 | 10   |   


Fragmento de código en C que muestra diferentes tipos de operadores

```C
     int a = 21;
     int b = 10;
 
     printf("a= %d  b=%d\n", a, b);
     printf("a == b   %d\n", a==b);
     printf("a < b   %d\n", a<b);
     printf("a > b   %d\n", a>b);
     printf("a <= b   %d\n", a<=b);
     printf("a >= b   %d\n", a>=b);
     printf("a != b   %d\n", a!=b);
     printf("a & b   %d\n", a&b);
     printf("a | b   %d\n", a|b);
      printf("a && b   %d\n", a&&b);
     printf("a || b   %d\n", a||b);   
     printf("!(a == b)   %d\n", !(a==b));
 
     a = 5;
     b = 6;
     printf("\n\na= %d  b=%d\n", a, b);
     printf("a == b   %d\n", a==b);
     printf("a < b   %d\n", a<b);
     printf("a > b   %d\n", a>b);
     printf("a <= b   %d\n", a<=b);
     printf("a >= b   %d\n", a>=b);
     printf("a != b   %d\n", a!=b);
     printf("a & b   %d\n", a&b);
     printf("a | b   %d\n", a|b);
     printf("a && b   %d\n", a&&b);
     printf("a || b   %d\n", a||b);     
     printf("!(a == b)   %d\n", !(a==b));

```


Resultado de ejecución.

``` 
a= 21  b=10
a == b   0
a < b   0
a > b   1
a <= b   0
a >= b   1
a != b   1
a & b   0
a | b   31
a && b   1
a || b   1
!(a == b)   1


a= 5  b=6
a == b   0
a < b   1
a > b   0
a <= b   1
a >= b   0
a != b   1
a & b   4
a | b   7
a && b   1
a || b   1
!(a == b)   1

```


### Precedencia de los operadores
La tabla muestra las precedencias de los operadores en orden decreciente, los de mayor precedencia en la primera fila. Dentro de la misma fila, la prioridad se decide por el orden de asociatividad.

| Operadores | Asociatividad |
| ---- | ---- |
| () [] .      | Izquierda a derecha |  
| ! ~ - ++ -- &(dirección) |Izquierda a derecha (Operadores unitarios) |
| * / %   | Izquierda a derecha | 
| + -     | Izquierda a derecha | 
|<< >> | Izquierda a derecha (Operadores a nivel de bits) | 
|< <= > >= | Izquierda a derecha | 
| == !=   | Izquierda a derecha | 
| &  |   Izquierda a derecha |  
| ^  |   Izquierda a derecha |  
| |  |   Izquierda a derecha |  
| &&  |   Izquierda a derecha |  
| ||  |   Izquierda a derecha |  
| ?:  |   Derecha a izquierda |  
| = *= /= %= &= ^= |= <<= >>= |  Derecha a izquierda | 
| ,  |   Izquierda a derecha | 

Es importante no confundir el operador de comparación **==** con el de asignación **=**

La asociatividad nos dice en qué orden se aplican los operadores en expresiones complejas, por ejemplo:


```C
int a, b, c, d, e; 
b = c = d = e = 10;
```
En este caso a todas las variables se les asigna el mismo valor, empezando con **e** a quien se le asigna el valor **10**.

```C
a = b * c + d * e;
```


El operador * tiene mayor precedencia que **+** e **=**, por lo tanto se aplica antes, después se aplica el operador **+**, y por último el  **=** . El resultado final será asignar a **a** el valor **200**.

