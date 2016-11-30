# Funciones en C

* **P01.** Productos usando sumas. Escriba una función que reciba dos números enteros positivos y regrese el producto de ambos. El producto debe ser calculado usando exclusivamente sumas. Desde la función principal lea con el formato *valor1 * valor2*, e invoque a la función para calcular el producto. 

``` 
8 * 9
El producto es  72 
12 * 25
El producto es  300 
```

***


* **P02.** Calcular X<sup>n</sup> usando multiplicaciones.
Escriba una función que reciba dos números enteros positivos y calcule X<sup>n</sup> usando la función de multiplicaciones del ejercicio anterior.  Desde la función principal lea con el formato *Valor ^ exponente*, e invoque a la función para calcular la potencia. 

```
9 ^ 3 
Respuesta 729 
2 ^ 8 
Respuesta 256 
8 ^ 3 
Respuesta 512 
```

***

* **P03.**  Ingresar un valor entero (entre 0 y 999) e imprimir el valor en palabras. Usar funciones a) Unidades, b) decenas, c) centenas  y otras funciones que considere para casos especiales como el once, doce, ...

En la función principal únicamente haga la lectura y cálculos que requiera y la(s) llamada(s) a la(s) función(es) que impriman lo solicitado.

```
93
 noventa y tres
902
 novecientos dos
69
 sesenta y nueve
```

***

* **P04.**  Leer desde un archivo redireccionado una lista de fracciones (cualquier cantidad de parejas de números hasta llegar al final de archivo). Calcule e imprima  la suma de las fracciones en formato reducido:

Por ejemplo suponga que el archivo a redireccionar tiene las siguientes parejas de fracciones:
```
2 2 
3 4 
4 5 
4 3 
3 4
```


Al usar el algoritmo común de suma de fracciones (sin reducir), obtendrá el siguiente resultado:
```
2224 / 480
```


Pero usando las fracciones reducidas se debe llegar a:

```
139 / 30
```
siendo este el resultado esperado.


***

* **P05.** Operaciones con números complejos
Se pedirán 2 números complejos, es decir 2 parejas de números. Todos los operandos son de tipo double. El programa toma los dos números complejos y muestra el resultado de la realización de las 4 operaciones básicas: suma, resta, multiplicación y división. 

Por ejemplo para suma puede hacer la siguiente función: 

```C
void suma( double r[2], double a[], double b[] )
{
  /*  código para la suma ...  r = a+b*/
}
```

Un ejemplo de ejecución

```
1 2
1 2
(1.000 + 2.000i) + (1.000 + 2.000i) = (2.000 + 4.000i)
(1.000 + 2.000i) - (1.000 + 2.000i) = (0.000 + 0.000i)
(1.000 + 2.000i) * (1.000 + 2.000i) = (-3.000 + 4.000i)
(1.000 + 2.000i) / (1.000 + 2.000i) = (1.000 + 0.000i)
```

Otro ejemplo de ejecución:
```
2 4
1 2
(2.000 + 4.000i) + (1.000 + 2.000i) = (3.000 + 6.000i)
(2.000 + 4.000i) - (1.000 + 2.000i) = (1.000 + 2.000i)
(2.000 + 4.000i) * (1.000 + 2.000i) = (-6.000 + 8.000i)
(2.000 + 4.000i) / (1.000 + 2.000i) = (2.000 + 0.000i)
```

*** 

* **P06.**   Evaluación de polinomios, el programa debe recibir un valor para la variable **X**, el grado del polinomio **G** y la lista de coeficientes que conforman el polinomio.


| Elemento | Descripción |
| :----: |  -----  |
| X            | valor de X en el polinomio |
| G            | grado del polinomio (recuerde que un polinomio grado 2  tiene 3 coeficientes: a0 + a1 * x + a2  x^2  |
| Coeficientes | Coeficientes del polinomio empezando por el coeficiente de grado mayor (G+1 coeficientes)| 
 

En el siguiente ejemplo se muestra en las primeras 3 líneas la entrada, y enseguida, la salida con los productos que deben ser generados en cada paso para evaluar el polinomio.
```
2.0
4
1 1 1 1 1

[0] 1.00 * 1.00   [1] 2.00 * 1.00    [2] 4.00 * 1.00    [3] 8.00 * 1.00    [4] 16.00 * 1.00 
31.00000000
```


Otro ejemplo:
```
10.0
3
1.5 0 2.0 1
[0] 1.00 * 1.00   [1] 10.00 * 2.00     [2] 100.00 * 0.00    [3] 1000.00 * 1.50 
1521.0000000
```

***

* **P07.** Secuencias saltarinas
Una secuencia de *N* enteros se llama una secuencia saltarina si el valor absoluto de las diferencias entre elementos consecutivos toman todos los posibles valores desde 1 hasta N-1. 

Por ejemplo, la secuencia de 4 enteros 1, 4, 2, 3 es una secuencia saltarina porque las diferencias absolutas son 3 (\|1-4\|=3), 2 y 1, respectivamente. 

Por otro lado, la secuencia de 5 enteros 3, 1, 5, 1, 2 no es una secuencia saltarina porque las diferencias absolutas son 2, 4, 4 y 1, respectivamente, es decir, falta el número 3.
 
Dado un número *N* y una secuencia de *N* números X<sub>1</sub>, ..., X<sub>N</sub> podemos decidir si esta secuencia es saltarina o, si no lo es.

Especificación:
La entrada consiste de un número entero *N*, que tendrá un valor entre 2 y 1000, seguido de *N* números enteros X<sub>1</sub>, X<sub>2</sub>, ..., X<sub>N</sub> cada uno con valor entre -999 y 999. El programa se detiene al encontrar   N = 0 . La salida consiste en mostrar un mensaje diciendo si la secuencia es o no saltarina


Ejemplo de ejecución:
```
4 
1 4 2 3
La secuencia es saltarina

5 
1 4 2 -1 6
La secuencia no es saltarina

0
```

***


* **P08.** Multiplicación de matrices.
Este programa deberá leer por teclado N que corresponde al número de filas y de columnas para dos matrices de *N x N*, que leerá enseguida. El programa deberá mostrar el resultado de multiplicar las dos matrices. 

Ejemplo de ejecución:
```
3

1 0 0
0 1 0
0 0 1

1 2 3
4 5 6
7 8 9

Resultado:
1 2 3
4 5 6
7 8 9
```
Otro  ejemplo de entrada:

```
3

1 0 0
0 2 0
0 0 3

1 2 3
4 5 6
7 8 9

Resultado
 1  2   3
 8 10  12
21 24  27
```

***

* **P09.** Este programa deberá leer un arreglo de cadenas, que podemos verlo como una matriz de caracteres:

```C
#include <stdio.h>
#define C 10
#define F 10

int main(){
 char palabras[F][C];
 int i;

 for(i=0; i<F; i++)
 gets(palabras[i]); 

 for(i=0; i<F; i++)
 printf("%s\n", palabras[i]);
        return 0;
}
```

Como se puede ver en el ejemplo, `palabras[i]`, es "como si fuera una variable" sólo que deben verlo como un arreglo de variables donde cada variable administra una cadena.

El problema consiste en leer *N* cadenas, todas las cadenas a lo más son de *C* caracteres. y deberán imprimirlas como se muestra en el ejemplo:

Considere:

|Variable |Descripción|
| :----: | :----- |
| 3<F<50 |    número de líneas de texto|
| 3<C<50 |    número de caracteres en cada línea |

Las cadenas se leerán desde la entrada estándar  donde la primer línea indica el número de cadenas que se leerán enseguida. Ver el siguiente ejemplo:

Ejemplo de entrada
```
10
uno
dos  
trece
cuatro
cinco mil
seis
siete 
ocho 
nueve mil
diez
```


Salida para el ejemplo:
```
Texto de arriba hacia abajo 
u d t c c s s o n d 
n o r u i e i c u i 
o s e a n i e h e e 
    c t c s t o v z 
    e r o   e   e   
      o             
        m       m   
        i       i   
        l       l   
                    
Texto de arriba hacia abajo (invertido) 
d n o s s c c t d u 
i u c i e i u r o n 
e e h e i n a e s o 
z v o t s c t c     
  e   e   o r e     
            o       
  m       m         
  i       i         
  l       l         
                    
Texto de abajo hacia arriba 
                    
        l       l   
        i       i   
        m       m   
      o             
    e r o   e   e   
    c t c s t o v z 
o s e a n i e h e e 
n o r u i e i c u i 
u d t c c s s o n d 

Texto de abajo hacia arriba (invertido) 
                    
  l       l         
  i       i         
  m       m         
            o       
  e   e   o r e     
z v o t s c t c     
e e h e i n a e s o 
i u c i e i u r o n 
d n o s s c c t d u 
```

Para facilitar las pruebas, lea los datos desde un archivo (redireccionamiento) donde la primer línea indica el número de cadenas que continuan en cada línea.

```
$ more vectorCadenas.in 
10
uno
dos  
trece
cuatro
cinco mil
seis
siete 
ocho 
nueve mil
diez

$ ./a.out < vectorCadenas.in 

   Salida de su programa
```


* **P10.**  El siguiente es un código que hace uso de algunas funciones para manejo de cadenas
usando la biblioteca de `string.h`, su trabajo es: sin usar la biblioteca de `string.h`, hacer
las funciones necesarias para que dicho programa siga funcionando.

```C
#include <stdio.h>
#include <string.h>
#define T 100
int main()
{
	char t1[T];
	char t2[T];
	char t3[T], t4[T];
	int i;

	//capturar 2 cadenas	
	gets(t1);
	gets(t2);

	printf("Cadenas introducidas:\n %s\n %s\n", t1, t2);

	//copia y concatena
	strcpy(t3, t1);
	strcat(t3, t2);
	printf("despues de usar strcpy y strcat\n");
	puts(t3);

	//longitud de la cadena
	printf("La longitud de la cadena %s es %d \n", t1, (int)strlen(t1));	
	printf("La longitud de la cadena %s es %d \n", t2, (int)strlen(t2));	
	printf("La longitud de la cadena %s es %d \n", t3, (int)strlen(t3));	

	
	//orden alfabetico
	i=strcmp(t1,t2);		
	if(i==0)
		printf("Las cadenas %s y %s son iguales lexicograficamente \n", t1, t2);	
	else if(i>0)
		printf("%s > %s (lexicograficamente) \n", t1, t2);	
	else
		printf("%s < %s (lexicograficamente) \n", t1, t2);	

	//copia los primeros n bytes de una cadena a otra cadena.
	i=4;
	strncpy(t4, t3, i);
	t4[i]='\0';
	printf("Los primeros %d caracteres de %s son %s\n", i, t3, t4);

	i=6;
	strncpy(t4, t3, i);
	t4[i]='\0';
	printf("Los primeros %d caracteres de %s son %s\n", i, t3, t4);


	//strncat
	i=4;
	strncpy(t4, t3, i);
	t4[i]='\0';
	strncat(t4, t3, i);
	t4[i<<1]='\0';
	printf("despues de strncpy y strncat t4 = %s n\n",  t4);

	return 0;
}
```
[Código para descargar ](https://github.com/moiseserg/peUTM/blob/master/cadenasCaracteres/ejemploStringH.cpp)


***

* **P11.** El programa deberá reconocer de un texto todas las palabras y mostrarlas ordenadas en orden ascendente (A a Z).

En el ejemplo del archivo de entrada se tiene un texto como el que se muestra.

```
$ more disney.in 
Adventures in Disneyland

Two blondes were going to Disneyland when they came to a fork in the
road. The sign read: Disneyland Left.

So they went home.

```

Al enviar dicho archivo como entrada a su programa deberá mostrar las  palabras encontradas (sin repetirlas) en orden ascendente.

```
./a.out < disney.in 
a
adventures
blondes
came
disneyland
fork
going
home
in
left
read
road
sign
so
the
they
to
two
went
were
when
```



  **Nota:** use las funciones para manejo de cadenas de `<string.h>` (si lo considera). Tome en cuenta que  las palabras no tendrán una longitud mayor a 20 caracteres.



***


* **P12.** Intersección de conjuntos

Este programa deberá leer por teclado N que corresponde al los siguientes valores v<sub>0</sub>, v<sub>1</sub>, v<sub>2</sub>... v<sub>N</sub>. 
Posteriormente leera otro número M que corresponde al los siguientes valores  v<sub>0</sub>, v<sub>1</sub>, v<sub>2</sub>... v<sub>M</sub>. 


El programa deberá mostrar únicamente los números que están en ambos arreglos, es decir la intersección de ambos conjuntos. En la salida, los datos deberán estar ordenados de menor a mayor. 
Tome en cuenta las siguientes suposiciones:


* Los arreglos no están ordenados necesariamente.
* El número de elementos del arreglo es como máximo 1000.
* Los datos en los vectores de entrada no contienen elementos repetidos.

Como ejemplo de entrada:
```
$ more entrada.in 
6
3 4 10 6 8 7
9
2 4 6 8 10 12 14 16 5
```
Al ejecutar el programa, la salida es:

``` 
$ ./a.out < entrada.in 
4 6 8 10
```



***



* **P13.** Unión de conjuntos

Este programa deberá leer por teclado N que corresponde al los siguientes valores v<sub>0</sub>, v<sub>1</sub>, v<sub>2</sub>... v<sub>N</sub>. 
Posteriormente leera otro número M que corresponde al los siguientes valores v<sub>0</sub>, v<sub>1</sub>, v<sub>2</sub>... v<sub>M</sub>. 

El programa deberá mostrar los números que están al menos uno de los dos arreglos, es decir la unión de ambos conjuntos. En la salida, los datos deberán estar ordenados de menor a mayor. 

Tome en cuenta las siguientes suposiciones:
* Los arreglos no están ordenados necesariamente.
* El número de elementos del arreglo es como máximo 1000.
* Los datos en los vectores de entrada no contienen elementos repetidos.

Como ejemplo de entrada:
```
$ more entrada.in 
6
3 4 10 6 8 7
9
2 4 6 8 10 12 14 16 5 
```

 
Al ejecutar el programa, la salida es:
```
$ ./a.out < entrada.in 
2 3 4 5 6 7 8 10 12 14 16
```



***



***




## Problemas con recursividad

* **P01.** Leer un número en base 10 y convertirlo a otra base usando recursividad
```
10101
10101 (b10) = 2775 (b16)
```


```
1024
1024 (b10) = 400 (b16)
```

```
1000
1000 (b10) = 33220 (b4)
```

***

* **P02.** La conjetura de Collatz se indica de la siguiente manera:
Sea la siguiente operación, aplicable a cualquier número entero positivo:

a) Si el número es par, se divide entre 2.

b) Si el número es impar, se multiplica por 3 y se suma 1.

c) Detenerse cuando el valor es 1.

Leer un número entero e imprimir los valores de la serie usando una *función recursiva*.

```
17
17 52 26 13 40 20 10 5 16 8 4 2 1 
```

```
5
5 16 8 4 2 1 
```

```
22
22 11 34 17 52 26 13 40 20 10 5 16 8 4 2 1 
```

* **P03.** Usar el algoritmo de euclides para calcular el máximo común divisor  de dos números enteros (ver pág 119 del libro de Estructuras de datos de Osvaldo Cairó, para los detalles)

```
2353 1651
mcd es 13
```

```
12 18
mcd es 6
```


Encontrar el valor de f(x) que está dada como:

```
	f(0) = 0
	f(x) = x + f(x-1)     para x>=0
```

por ejemplo para x=3

```
f(3) = 3 + f(2)
f(2) = 2 + f(1)
f(1) = 1 + f(0)
f(0) = 0             <-- caso base
```

En la siguiente imagen se aprecia la recursividad para calcular fibonacci de 6  **f(6)**.
![Fibonacci de 6](https://github.com/moiseserg/peUTM/blob/master/images/fibo6.png)



Nota: usar recursividad para este problema

```
2
  suma = 3
```


```
3
  suma = 6
```

```
10
  suma = 55
```




* **P04.** Combinaciones sin repetición:  [ver liga](http://www.sangakoo.com/es/temas/combinaciones-sin-repeticion)

Las combinaciones sin repetición de *n* elementos tomados de *k*  en *k* son los diferentes grupos de  *k* elementos que se pueden formar a partir de estos *n*  elementos, de modo que dos grupos se diferencian solamente si tienen elementos distintos (es decir, no importa el orden). Se representan por *C<sub>n,k</sub>*
Que puede calcularse con la siguiente expresión:

![formula combinatoria](https://github.com/moiseserg/peUTM/blob/master/images/formulaCombinatoria.png)


El problema consiste en calcular los coeficientes de la fórmula de combinatoria usando recursividad, tome como referencia la siguiente ilustración:

![combinatoria](https://github.com/moiseserg/peUTM/blob/master/images/combinatoria.png)


* **P05.** Escribir de manera recursiva las siguientes funciones de cadenas y hacer un programa que muestre su uso:
* strcat
* strcpy
* strncpy
* strcmp
* strlen
* strtok


* **P06.** Escribir un programa que calcule las siguientes sumatorias usando para cada una, una función recursiva. Las fórmulas a la derecha serán usadas para comprobar sus resultados.

![sumatorias](https://github.com/moiseserg/peUTM/blob/master/images/sumatorias.png)

Introducir un valor para **n** por teclado, y ejecutar cada una de las cuatro funciones por separado para calcular y mostrar las sumatorias, respectivamente. Sugerencia para mejorar el ejercicio: para calcular las potencias usar exponenciación rápida (**P09**).

* **P07** Conteo de manchas

Escriba un programa que dada una matriz con valores en binario, calcule y muestre el grupo más grande de valores, considerando una 4-vecindad.

![conteo](https://github.com/moiseserg/peUTM/blob/master/images/conteo.png)


* **P08** Suma de elementos en un vector

Escriba un programa en donde mantenga un vector con valores enteros. Escriba una función recursiva que calcule la suma de los valores contenidos en el vector.

* **P09** Exponenciación rápida

Escriba un programa para calcular X<sup>n </sup> usando exponenciación rápida, use la siguiente aproximación

* X<sup>n </sup> = X<sup> n/2 </sup> * X<sup> n/2 </sup> cuando n es par
* X<sup>n </sup> = X<sup> n/2 </sup> * X<sup> n/2 </sup> * X cuando n es impar

considere n/2 como el piso o cociente  de la división entera.


* **P10** Escribir un programa que contenga una función que reciba dos vectores con valores numéricos enteros. 
La función deberá regresar 1 si ambos vectores contienen los mismos elementos. Los vectores no necesariamente tienen los elementos en el mismo orden.



* **P11** Hacer los problemas 12 y 13 (union e intersección de conjuntos) usando recursividad

* **P12**  Hacer un programa con una función que reciba un vector (y los parámetros adicionales que requiera), la función deberá calcular el valor máximo y mínimo contenido en el vector.

* **P13**  Recibir un vector con valores enteros e indicar con una función recursiva si el vector contiene una secuencia de valores creciente (regresar 1, por ejemplo: 2, 4, 5, 6, 10), decreciente (regresar -1, por ejemplo 10, 5, 2 , 1) o si no es creciente ni decreciente (regresar 0, casos en que no sean crecientes en todos los valores ni decrecientes por ejemplo: 0 1 2 3 2).



* **P14**  Programar un algoritmo recursivo que permita hacer la división por restas sucesivas.

``` 
    int division (int a, int b)
    {
	if(b > a) return 0;
	else
	    return division(?, ?) + ?;
    }
```

* **P15**  Programar un algoritmo recursivo que permita invertir un número. Ejemplo: Entrada: 123 Salida: 321


``` 
     int invertir (int n)
    {
	if (n < 10)         //caso base
	    return n;
	else
	    return (?) + invertir (?  ) * 10;
    }
```


* **P16**   Programar un algoritmo recursivo que permita hacer una multiplicación, utilizando el método Ruso.
[Link](https://es.wikipedia.org/wiki/Multiplicaci%C3%B3n_por_duplicaci%C3%B3n)

``` 
     int mult_rusa(int A, int B)
    { 
        if(A==1){
	    return (B);
	}
	if(A%2!=0){
	     return(B+mult_rusa( A/2 , B*2));
	}	 
	return(mult_rusa( A/2 , B*2));	                                
    } 
```





* **P17**    Programar un algoritmo recursivo que determine si un número es impar utilizando recursividad cruzada.

``` 
      int esPar(int n){
		if(n==0) 
                     return 1;		
                return esImpar(n-1);
	}
 
	int esImpar(int n){
		if(n==0) 
                    return 0;
		return esPar(n-1);
	}
```

Mostrar cómo se van haciendo las llamadas, para entender la recursividad.



* **P18**   Programar un algoritmo recursivo que permita sumar todos los elementos de una matriz de *nxm*.




* **P19**   Programar un algoritmo recursivo que permita generar la siguiente matriz:

``` 
0 0 0 0 1
0 0 0 1 2
0 0 1 2 3
0 1 2 3 4
1 2 3 4 5   
```



* **P20**   Programar un algoritmo recursivo que permita generar la siguiente matriz:

``` 
1 1 1 1 1
1 2 2 2 2
1 2 4 4 4
1 2 4 8 8
1 2 4 8 16  
```