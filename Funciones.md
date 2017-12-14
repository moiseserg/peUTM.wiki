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

## Función que imprime una secuencia de números desde un valor inicial hasta otro final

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

```C
int main(){
 	int i, j, n, incI, incJ;
 	scanf("%d", &n);

 	for( i=1, j= 1, incI=1, incJ=2; 
 		n>0; 
 		i+= incI, j+=incJ, incI++, incJ++, n--  )
 		imprimeIniFin(i, j);
}
```

Donde:
* **i** es la variable que controla el valor inicial de la línea en cada iteración. **i** cambia en incrementos controlados por **incI**. Su primer valor es 1.
* **j** es la variable que controla el valor final de la línea en cada iteración. **j** cambia en incrementos controlados por **incJ**. Su primer valor también es 1.
* **incI** tiene como **valor inicial 1**, la segunda vez debe valer 2, etc. 
* **incJ** tiene como **valor inicial 2**, la segunda vez debe valer 3, etc.

El programa completo es:


```C
#include <stdio.h>

void imprimeIniFin(int ini, int fin){
  int i;
  for(i = ini ; i <= fin ;  i++)
     printf("%4d", i);
  printf("\n");
}

int main(){
 	int i, j, n, incI, incJ;
 	scanf("%d", &n);

 	for( i=1, j= 1, incI=1, incJ=2; 
 		n>0; 
 		i+= incI, j+=incJ, incI++, incJ++, n--  )
 		imprimeIniFin(i, j);
}
```

Algunas ejecuciones:
```
5
   1
   2   3
   4   5   6
   7   8   9  10
  11  12  13  14  15

7
   1
   2   3
   4   5   6
   7   8   9  10
  11  12  13  14  15
  16  17  18  19  20  21
  22  23  24  25  26  27  28
```

## Función que toma un número romano y lo muestra en arábigo.

Se simplifica el problema si se realiza una función que reciba como parámetro un valor entero `char c`. Dependiendo de `c`, se deberá generar un valor entero que corresponde con la letra identificada, y 0 en caso de que sea inválido.

```C
int valorRomano(char c){
	
	switch(c){
		case 'I': return 1;
		case 'V': return 5;
		case 'X': return 10;
		case 'L': return 50;
		case 'C': return 100;
		case 'D': return 500;
		case 'M': return 1000;		
	}
	return 0;
}
``` 

Usando la función `valorRomano(char c)` se puede obtener caracter a caracter de alguna función, por ejemplo denominada:

```C
int getArabigo(char r[]);
```

ésta recibe una cadena de caracteres y regresa un valor entero. En este problema es importante observar que si el valor de la letra que está a la derecha es menor que el valor del caracter actual, entonces el valor se está restando en lugar de sumarse, como se haría en el caso contrario.

Por lo que hay que recorrer caracter a caracter de la cadena:


```C 
for( i=0; r[i]!='\0' ; i++){
///////
}
```

y dependiendo del valor que está a la derecha tomar la decisión de sumar o restar:

```C 
if(valorRomano(r[i])<valorRomano(r[i+1]))
   suma -= valorRomano(r[i]);
else
   suma += valorRomano(r[i]); 
```

La función completa se muestra a continuación.

```C
int getArabigo(char r[]){
	int i, suma=0;
	
	for( i=0; r[i]!='\0' ; i++)
		if(valorRomano(r[i])<valorRomano(r[i+1]))
			suma -= valorRomano(r[i]);
		else
			suma += valorRomano(r[i]);

	return suma;
}
```
¿Qué pasa con el último caracter?, ¿con quien se compara?, ¿Por qué funciona, aún con ese caso particular?



# Paso por valor y por referencia

En las funciones se pueden enviar variables por valor o por referencia. Cuando se hace paso por valor se crea una copia en una variable  temporal (mientras se ejecuta la función) del valor que se envía a la función desde la llamada. En el paso por referencia se envía realmente la dirección donde está la variable original de manera física.

Ejemplo de paso por valor:


```C
#include <stdio.h>

void porValor(int a){
	printf("Antes de incrementar:  %d (dentro de la función)\n", a);
	a++;
	printf("Después de incrementar: %d (dentro de la función)\n", a);
}

int main(){
	int a = 1;
	printf("Antes de llamar a la función: %d\n",a);
	porValor(a);
	printf("Después de llamar a la función: %d\n", a);

}
```

Ejecución del código anterior:
```
./pasoPorValor 
Antes de llamar a la función: 1
Antes de incrementar:  1 (dentro de la función)
Después de incrementar: 2 (dentro de la función)
Después de llamar a la función: 1
```

Al inicio del `main` se imprime el valor de la variable `a`: `Antes de llamar a la función 1` . Se puede apreciar que la función recibe `a=1`,  al inicio de la función se  imprime el valor `Antes de incrementar  1 (dentro de la función)` y lo incrementa, para después imprimirlo nuevamente con su nuevo valor `Después de incrementar 2 (dentro de la función)`.

Después de ejecutar la función se vuelve a imprimir la variable original desde el `main`, mostrando que aunque el valor de la variable cambio dentro de la función, ésta se perdió al ser una copia, sin afectar el valor original en el `main`, generando el mensaje: `Después de llamar a la función: 1`.


Ejemplos de paso por valor:

```C
int valorRomano(char c){
  /// código que depende de la variable c
}
```

```C
void imprimeSecuencia(int n){
 /// código que depende de la variable n
}
```

***

## Paso por referencia de una variable

Tomando el siguiente ejemplo:

```C
void porReferencia(int *a){
	printf("Antes de incrementar:  %d (dentro de la función)\n", *a);
	(*a)++;
	printf("Después de incrementar: %d (dentro de la función)\n", *a);
}
int main(){
	int a = 1;
	printf("Antes de llamar a la función: %d\n",a);
	porReferencia(&a);
	printf("Después de llamar a la función: %d\n", a);

}
```

Su ejecución es:
```
./pasoPorReferencia 
Antes de llamar a la función: 1
Antes de incrementar:  1 (dentro de la función)
Después de incrementar: 2 (dentro de la función)
Después de llamar a la función: 2
```

***

## Ejemplo con vectores.

Suponga que se desea hacer un programa para leer un vector de números de punto flotante (máximo 100 elementos) y que calcule la media aritmética.

 
```C
int main(){
	//declaración del vector.
	double v[100];

	//variable para mantener el total de valores  en v[]
	int n;




	return 0;
}
```


Se puede crear una función que se encargue únicamente de leer los datos desde el teclado. Para ello, se deberá recibir la cantidad de elementos y los elementos como tal.

Suponga una entrada como la siguiente:


```
5
1.25
1.82
1.69
1.48
1.26
```

Entonces la función deberá leer al inicio la cantidad de elementos **n** y enseguida se puede usar un ciclo controlado por **n** para leer cada uno de los elementos del vector. 

La función puede además recibir una variable por referencia para guardar la cantidad de elementos leídos. 

```C
void lectura1(double v[], int *n){
	int i;
	int nn;
	//lectura de la cantidad de elementos en el vector.
	scanf("%d", &nn);

	//ciclo controlado por nn
	for(i=0; i<nn; i++ ){
		scanf("%d", &v[i]);
	}

	*n = nn; //se guarda la respuesta
}
```

Otra alternativa es regresar la cantidad de elementos leídos y no usar la variable **n** por referencia, sino regresar dicho valor usando la instrucción `return`.


```C
int  lectura2(double v[]){
	int i;
	int n;
	//lectura de la cantidad de elementos en el vector.
	scanf("%d", &n);

	//ciclo controlado por n
	for(i=0; i<n; i++ ){
		scanf("%d", &v[i]);
	}

	return n;
}
```


La llamada en la función `main` para usar la función `lectura1` tendría que ser de la siguiente manera:

```C
int main(){
	//declaración del vector.
	double v[100];

	//variable para mantener el total de valores  en v[]
	int n;

	lectura1(v, &n);

	return 0;
}
```

Note que `lectura1` recibe como primer parámetro `v` esto es la *dirección en memoria* en que inicia el vector. Así mismo, el segundo parámetro es `&n`, que es también una dirección de memoria, sólo que corresponde a la dirección de la variable `n`.



La llamada en la función `main` para usar la función `lectura2` tendría que ser de la siguiente manera:

```C
int main(){
	//declaración del vector.
	double v[100];

	//variable para mantener el total de valores  en v[]
	int n;

	n= lectura2(v);

	return 0;
}
```

Al igual que en la función anterior, `lectura2` recibe la *dirección en memoria* donde está el vector `v`. La diferencia es que obtiene como respuesta un valor, que corresponde a la cantidad de elementos leídos dentro del vector. Recordar que los índices de estos elementos inician en el índice `0` y terminan en  `n-1`.


### Cálculo de la media aritmética sobre el vector 

Para el cálculo de la media, se requiere el vector y la cantidad de elementos que hay en él. Puede enviarse la respuesta usando la instrucción return o usando una variable por referencia, se mostrarán ambos casos.




```C
double media1(double v[], int n){
	int i;
	double suma=0;

	//ciclo controlado por n
	for(i=0; i<n; i++ ){
		suma += v[i];
	}

	return suma/n;
}
```


Ahora la versión usando apuntadores:

```C
void media2(double v[], int n, double *media){
	int i;
	double suma=0;

	//ciclo controlado por n
	for(i=0; i<n; i++ ){
		suma += v[i];
	}

	//se almacena la respuesta en el apuntador
	*media =  suma/n;
}
```


## Ejemplo usando matrices

Suponga que en `main` está declarada la siguiente matriz 

```C
int main(){
	//declaración del vector.
	int  m[10][10]={
		{1,2,3},
		{4},
		{5,6,7,8,9}
	};
	return 0;
}
```

Con respecto a la matriz, suponiendo que la matriz está localizada en la dirección de memoria *0x1000*, responda las siguientes preguntas:

* ¿Qué imprime `printf("%p\n", m);`?
* ¿Qué imprime `printf("%p\n", m[0]);`?
* ¿Qué imprime `printf("%p\n", m[1]);`?
* ¿Qué imprime `printf("%p\n", m[9]);`?
* ¿Qué imprime `printf("%p\n", m+1);`?
* ¿Qué imprime `printf("%p\n", m[0]+2);`?
* ¿Qué imprime `printf("%p\n", m[1]+2);`?
* ¿Qué imprime `printf("%p\n", &m[0][2]);`?
* ¿Qué imprime `printf("%p\n", &m[1][2]);`?
* ¿Qué imprime `printf("%p\n", &m[4][2]);`?
* ¿Qué imprime `printf("%d\n", m[0][2]);`?
* ¿Qué imprime `printf("%d\n", m[2][0]);`?
* ¿Qué imprime `printf("%d\n", m[2][3]);`?
* ¿Qué imprime `printf("%d\n", m[1][2]);`?
* ¿Qué imprime `printf("%d\n", m[1][10]);`?


Suponga que se desea crear una función para mostrar los valores de la matriz.

### Mandando la matriz completa y mostrar todos los elementos

La función, debido a que no regresa valores, sería de tipo *void*.


```C
void imprimir(int m[10][10], int filas, int cols){

}
```

Notar que se envía como parámetro la matriz, ésta se pasa por referencia (se envía realmente la dirección de memoria donde están los datos, **C** entiende que es una matriz de ciertas dimensiones -por ello es necesario enviar las dimensiones en los corchetes- y el acceso a los elementos de la matriz es igual que en donde se envió la matriz como parámetro).  Con esto, cualquier cambio a los valores se verán reflejados en la matriz original.

La función se completaría, por ejemplo con el siguiente código.



```C
void imprimir(int m[10][10], int filas, int cols){
	int i, j;
	for(i=0; i<filas; i++ ){
		for(j=0; j<cols; j++ ){
			printf("%5d", m[i][j]);	
		}
		printf("\n");
	}
}
```

En esta función, **filas** y **cols** se pasan por valor, **m** se pasa por referencia.

Se invoca desde el *main* de la siguiente forma:

```C
int main(){
	//declaración del vector.
	int  m[10][10]={
		{1,2,3},
		{4},
		{5,6,7,8,9}
	};
	imprimir(m, 10, 10);
	return 0;
}
```


Generando la siguiente salida:

```
    1    2    3    0    0    0    0    0    0    0
    4    0    0    0    0    0    0    0    0    0
    5    6    7    8    9    0    0    0    0    0
    0    0    0    0    0    0    0    0    0    0
    0    0    0    0    0    0    0    0    0    0
    0    0    0    0    0    0    0    0    0    0
    0    0    0    0    0    0    0    0    0    0
    0    0    0    0    0    0    0    0    0    0
    0    0    0    0    0    0    0    0    0    0
    0    0    0    0    0    0    0    0    0    0
```

Recuerde que los elementos no inicializados explicitamente toman un valor de `0`.

### Otra forma de escribir la función imprimir
Como ejemplo, se realizará la misma función de imprimir usando una función que recibe un arreglo de una dimensión ( adelante, se enviará una fila de la matriz, la cual se puede accesar como m[**i**]) y lo imprime.


```C
void imprimirFila(int f[10], int cols){
	int j;
	for(j=0; j<cols; j++ ){
		printf("%5d", f[j]);	
}
```

Supongamos que se desea usar la función `imprimirFila` para imprimir los elementos de cada fila de la matriz, esto puede hacerse así:

```C
void imprimirMatriz(int m[10][10], int filas, int cols){
	int i, j;
	for(i=0; i<filas; i++ ){
		imprimirFila(m[i], cols);
		printf("\n");
	}
}
```


Note que al usar `imprimirFila` requiere que se envíe un arreglo de enteros, su **prototipo** indica que tiene como parámetros: `int f[10], int cols`, que corresponden a un vector de tipo `int` y un entero. Las matrices se accesan de la misma forma en la función `main`  y en la función `imprimirMatriz`. Por ello se envía como parámetro `m[i]`, de igual forma se podría enviar `&m[i][0]` -compruébalo tú mismo.

### Cálculo de la suma de los elementos de cada fila y columna.

Suponga que dada la matriz, se desea imprimir la suma de todos los elementos que hay en cada fila


```C
void sumasXfila(int m[10][10], int filas, int cols){
	int i, j;

	for( i=0; i<filas; 	i++ ){
		int suma=0;
		for( j=0; j<cols; 	j++ ){
			suma+=m[i][j];
		}
		printf("%d\n", suma);
	}
}
```
Puntos importantes:
* Recuerdar que cuando se deseen calcular sumas de varios elementos es importante identificar el punto en donde se debe inicializar algún acumulador.
* Tomar en cuenta que el ámbito de `suma` es dentro del ciclo for más externo, después de terminar el ciclo, dicha variable deja de existir. Tratar de acceder a la variable fuera del ciclo causaría un error.

* Un error común es inicializar suma de la siguiente forma:

```C
void sumasXfila(int m[10][10], int filas, int cols){
	int i, j;
	int suma=0;
	for( i=0; i<filas; 	i++ ){
		for( j=0; j<cols; 	j++ ){
			suma+=m[i][j];
		}
		printf("%d\n", suma);
	}
}
```

Esto calcularía la suma de todos los elementos de la matriz, siendo que el ejemplo tratado es con respecto a la suma de cada fila, por separado.


Al igual que el ejemplo anterior,  suponga que se desea hacer las sumas, pero por fila, note que puede hacerse una función que reciba un arreglo **uni**-dimensional calcule la suma e   regrese (o imprima, según se considere) la suma: 

```C
int sumaArreglo(int m[10], int n){
	int i, suma=0;
	for( i=0; i<n; 	i++ ){
		suma+=m[i];
	}
	return suma;
}
```

Tomando en cuenta la función `sumaArreglo`, una función que haga lo mismo que `sumasXfila` que use `sumaArreglo` puede escribirse como:

```C
void sumasXfila2(int m[10][10], int filas, int cols){
	int i, j;
	for( i=0; i<filas; 	i++ ){
		printf("%d\n", sumaArreglo(m[i], cols));
	}
}
```

Note que es más compacto y simple el código, lo que generalmente causa confusión en los estudiantes es la llamada a las funciones y la escritura del prototipo de las funciones. Para esto, tome en cuenta que `m[i]` es un arreglo de 1 dimensión. Por otro lado, acceder a `m[i][j]` es el dato en la posición `j` del renglón `i`. y `m` es la matriz completa.

Regresando a la función `main`  puede escribirse:


```C
int main(){
	//declaración del vector.
	int  m[10][10]={
		{1,2,3},
		{4},
		{5,6,7,8,9}
	};
	imprimir(m, 10, 10);
	sumasXfila(m, 10,10);
	return 0;
}
```

o usando la función `sumasXfila2`, con los mismos parámetros.

```C
int main(){
	//declaración del vector.
	int  m[10][10]={
		{1,2,3},
		{4},
		{5,6,7,8,9}
	};
	imprimir(m, 10, 10);
	sumasXfila2(m, 10,10);
	return 0;
}
```

Finalmente, suponga que tiene el siguiente `main`

```C
int main(){
	//declaración del vector.
	int  m[5][5]={
		{1,2,3},
		{4},
		{5,6,7,8,9},
		{1, -7, 2},
		{18}
	};
	int otro[5] = {2,9,3};	

	/**
	 * Aquí las siguientes llamadas
	 */
}
```

¿Qué imprimirían las siguientes llamadas?

* `sumasXfila (m, 5,5);`
* `sumasXfila2(m, 3,4);`
* `sumasXfila (m, 4,3);`
* `sumasXfila2(m, 2,5);`
* `sumasXfila2(m, 2,5);`

* `sumaArreglo(m[0], 3);`
* `sumaArreglo(m[2], 5);`
* `sumaArreglo(otro, 5);`
* `sumaArreglo(otro, 3);`

¿Qué valor generaría la siguiente llamada (note que hay errores)?
* `sumaArreglo(m[1], 7);`
* `sumaArreglo(otro, 7);`


## Problema *Descarga en el puerto*
Primero revise el texto en este  [link](https://omegaup.com/arena/problem/Descarga-en-el-puerto#problems)

Después de ejecutar las primeras tres instrucciones
```
D 001
D 007
D 200
```

La lógica del problema sugiere una estructura que vaya agregando elementos al final de una estructura tipo pila que puede modelarse con un arreglo de cadenas, que en otras palabras es una matriz de 2 dimensiones:


| Índice | valor | 
| :----: | :---- |
| 0      |   001 |
| 1      |   007 |
| 2      |   200 |


La matriz contendría la siguiente información si se considera como un arreglo de dos dimensiones:

| Fila\columna  |      0  |      1  |      2  |      3  |      4  |     ... |        | 
| :----:        | ----:   |   ----: |   ----: |   ----: |   ----: |  :----: |   ----: |
| 0             |  '0'    |    '0'  |    '1'  |    '\0' |    '\0' |    ...  |    '\0' |
| 1             |  '0'    |    '0'  |    '7'  |    '\0' |    '\0' |    ...  |    '\0' |
| 2             |  '2'    |    '0'  |    '0'  |    '\0' |    '\0' |    ...  |    '\0' |



El ejemplo de entrada maneja 3 casos: 
* Descargar un contenedor.
* Pregunta cuátos contenedores hay que quitar para poder llegar hasta alguno que se indica.
* Quitar el contenedor que está encima de los demás (en el tope).

La entrada de ejemplo completa es la siguiente:

```
D 001
D 007
D 200
P 007
P 001
T
T
P 001
```

Se empezará procesando la entrada. Este código se hará en el main auxiliándose de una función que tome una cadena de texto como parámetro y regrese un entero indicando la *orden*, por otro lado, usando paso por referencia se regresará el **id** del contenedor (si existe) en una cadena.

```C
int orden(char linea[], char id[]){
	char letra;
	//sscanf para leer datos desde una cadena
	sscanf(linea, "%c %s", &letra, id);
	
	switch(letra){
		case 'D': return 0;
		case 'T': return 1;
		case 'P': return 2;
	}

	return -1; //por si hubiese alguna orden no reconocida
}
```


El cuerpo del `main` y la lógica para responder a alguna de las 3 órdenes  puede quedar de la siguiente forma:


```C
int main(){
	char cargas[100][20], linea[25], id[20];
	int numContenedores = 0;

	while(1){
		fgets(linea, 25, stdin);

		//salir si no hay más ordenes
		if(feof(stdin))
			break;
		
		int opc = orden(linea, id); 
		switch(opc){
			case 0: insertar(?);
					break;
	
			case 1: quitar(?);
					break;

			case 2: preguntar(?);
					break;
		}
	}
}
```


En los 3 casos de `main` se realiza alguna acción que estamos por definir en las siguientes líneas. Por ahora, para probar que la función `orden` trabaja correctamente puede agregarse después de su llamada algo como: 

```C
	printf("Orden %d ", opc);
	if(opc != 1)
		printf("%s\n", id);
	else 
		printf("\n");
```

con fines únicamente de comprobar el funcionamiento correcto de la función orden - este código después puede comentarse para evitar que se ejecute en la versión final. Si es el caso, se apreciará la siguiente salida.

```
./descargaPuerto < descargaPuerto.in 
Orden 0 001
Orden 0 007
Orden 0 200
Orden 2 007
Orden 2 001
Orden 1 
Orden 1 
Orden 2 001
```

### Función `insertar`

La función `insertar` debe colocar un elemento al final de la pila, note que el valor de `numContenedores` corresponde exactamente con la posición en que debe colocarse el `id`; después de agregarse el contenedor debe incrementarse en 1 `numContenedores`. Note que esta variable contiene la cantidad de elementos que hay en la **pila** y además cuando se quiere insertar indica la posición para insertar el siguiente elemento de la pila.

Basado en lo anterior, la función insertar recibe:

* La matriz `cargas[100][20]` por referencia, que es el sitio donde se almacenará el identificador.
* `id[20]` (identificador) por referencia - porque los vectores se pasan por referencia.
* `numContenedores` por referencia, para poderlo modificar dentro de la función.


```C
void insertar(char cargas[100][20], char id[20], int *numC){
	
	int n=*numC;
	strcpy(cargas[n], id); 
	n++;
	*numC = n;
}
```

para acceder al valor de `numC`  se antepone un `*`, este permite obtener el valor que está almacenado en la variable `numC`, recuerde que esta variable almacena una dirección en donde se ubica un valor entero. Si no se desea usar la variable `n`, puede usarse directamente el valor en la dirección almacenada en `numC` usando el operador de desreferenciación `*`, como en el siguiente código.


```C
void insertar(char cargas[100][20], char id[20], int *numC){
	strcpy(cargas[ *numC ], id); 
	(*numC)++;
}
```

Esta implementación tiene la desventaja que siempre se insertan elementos al final de la estructura pila, sin verificar primero si hay espacio. Si se desea verificar antes de insertar elementos, para así no generar fallos en tiempo de ejecución por accesos incorrectos a zonas de memoria, puede hacerse una validación como la siguiente:



```C
void insertar(char cargas[100][20], char id[20], int *numC){

	if(*numC < 100){
		strcpy(cargas[ *numC ], id); 
		(*numC)++;
	}
	else 
		exit(EXIT_FAILURE);
}
```

* La función `strcpy` permite copiar la cadena que está contenida en `id` y guardarla en la fila `*numC` de la matriz **cargas**, note que esta fila es un arreglo unidimensional de caracteres, por lo tanto son del mismo tipo y [strcpy](http://c.conclase.net/librerias/?ansifun=strcpy) puede operar sobre ellos. No olvide incluir `string.h`.
* La función `exit(EXIT_FAILURE);` indica que se debe terminar el programa informando que fue por la detección de un fallo. Para usar esta función se debe incluir  la biblioteca `stdlib.h`.

### Función `preguntar`

Note que la función preguntar debe considerar que los datos están en un arreglo de cadenas (de manera abstracta), como ya se indicó anteriormente.


| Índice | valor | 
| :----: | :---- |
| 0      |   001 |
| 1      |   007 |
| 2      |   200 |

* Si se busca `200` la respuesta deberá ser 0, porque no se requiere quitar elementos para poder llegar al contenedor.
* Si se busca `007` la respuesta deberá ser 1, porque  se requiere quitar 1 elemento para poder llegar al contenedor.
* Si se busca `001` la respuesta deberá ser 2.

Si se tiene el escenario anterior,  la variable `numContenedores = 3`. Por lo tanto, se puede usar para recorrer la pila desde el *tope* para buscar el elemento indicado. 

Los parámetros son prácticamente los mismos, con la excepción de que no se debe modificar la variable que indica el número de contenedores en la pila, y deberá regresar una respuesta que corresponde al número de contenedores que deben quitarse para llegar al que tiene el identificador recibido como parámetro.


```C
int preguntar(char cargas[100][20], char id[20], int numC){
	int resp =0;
	for(numC--; numC>=0 ; numC--, resp++){
		if(strcmp(cargas[numC], id)==0){
			return resp;
		}
	}
	return -1; //error el contenedor no está
}
```

* La inicialización del `for` indica que `numC` debe disminuirse en 1, para tener el índice en que está el elemento que está en el tope.
* La función `strcmp` regresa `0` si las cadenas son iguales, vea el siguiente [link ](http://c.conclase.net/librerias/?ansifun=strcmp) para mayores detalles.
* Se agregó un valor de retorno de `-1` que permite indicar que el contenedor no está en la pila, aunque el problema no contempla este caso.

El resto del código se deja a consideración del lector.




