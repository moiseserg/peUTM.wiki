# Qué es un arreglo

Un **arreglo es** un grupo consecutivo y enumerado de localidades de memoria relacionadas por el hecho de que tienen el mismo nombre y el mismo tipo. 

Para hacer referencia a una localidad o a un elemento del arreglo en particular, especificamos el nombre del arreglo y la posición numérica del elemento en particular dentro del arreglo usando un valor entero mayor o igual a cero.

## Ejemplo de arreglo

La siguiente figura muestra un arreglo con 7 elementos:

![ejemplo de vector](https://github.com/moiseserg/peUTM/blob/master/images/ejmVector.png)

* El primer elemento está ubicado en la posición 0, el segundo elemento en la posición 1, y así sucesivamente.
* Es importante recalcar que todos los elementos de un arreglo son del mismo tipo.
* Los nombres de los arreglos siguen las mismas reglas que para las funciones y variables: deben empezar por una letra o guión bajo y pueden contener enseguida cualquier combinación de letras, dígitos o guiones bajos.
* Es posible hacer referencia a cualquiera de estos elementos al dar el nombre del arreglo seguido por la posición  numérica (entera mayor o igual a cero) del elemento en particular dentro de corchetes ([]).

## Ejemplos  de declaración de arreglos

En el siguiente ejemplo se declaran dos arreglos:
* El primero cuyo identificador es **v** tiene 7 elementos cuyos miembros son: `v[0]`, `v[1]`,... , `v[6]`. 
* El arreglo **letras** es de tipo *char* y contiene 4 elementos:  `letras[0]`, `letras[1]`, `letras[2]` y  `letras[3]`.

```C
int v[7];
char letras[4];
```

Las siguientes declaraciones de arreglos inicializan su contenido:
```C
int v[7]={1, 3, -5};
char letras[4]= {'a', '-', '8', '*'};
```

* Los arreglos se inicializan con los valores indicados entre llaves:  **{ }**. Los valores no inicializados toman un valor de cero, siempre y cuando se haya indicado al menos un valor.
* Los arreglos no inicializados (como el ejemplo anterior) tienen valores iniciales indeterminados.

* Los elementos del arreglo **v** se inicializan con los siguientes valores:

| Elemento | valor |
| ----- | ----- |
| `v[0]`|  1 |
| `v[1]`|  3 |
| `v[2]`|  -5 |
| `v[3]`|  0 |
| `v[4]`|  0 |
| `v[5]`|  0 |
| `v[6]`|  0 |

* recuerde que si al menos un elemento se inicializa, el resto de elementos toman un valor de 0.

Los elementos del arreglo  **letras**,  toman los siguientes valores:

| Elemento | valor |
| ----- | ----- |
| `letras[0]`|  'a' |
| `letras[1]`|  '-' |
| `letras[2]`|  '8' |
| `letras[3]`|  '*' |


Se pueden combinar declaraciones de arreglos y variables normales, por ejemplo:

```C
unsigned int v[7]={1, 3}, x, y[5];
```

## Inicialización de cadenas

Los arreglos de elementos tipo *char* se usan para procesar texto. La siguiente inicialización:

```C
char palabra[7]="hola";
```

Es equivalente a:

```C
char palabra[7]={'h', 'o', 'l','a', '\0'};
```
**Note**:
* En el primer ejemplo se usan comillas dobles: **"**, ... esto permite declarar un vector de manera más natural sin necesidad de escribir elemento por elemento usando comillas simples. Estos arreglos se les denomina cadenas.
* De manera automática, después de el último caracter se agrega un `'\0'`, se le llama **final de cadena**, cuyo valor en ASCII es **0**.
* En el segundo ejemplo se agrega explícitamente el `'\0'` aunque no es necesario, ya que recordamos que los elementos no inicializados se toman como **0**.
* Recuerde que si se desea inicializar elemento por elemento, se deben usar comillas simples. En caso contrario, usar comillas dobles.


Es posible hacer una declaración como la siguiente:
```C
char palabra[]={'h', 'o', 'l','a', '\0'};
char otro[]="otro";
```
El compilador calcula directamente el tamaño, en este caso de 5 para ambas cadenas.
* Recuerde que la cadena **otro** tiene al final de manera implícita el caracter `'\0'`.


Otro caso muy peculiar es el siguiente:

```C
char palabra[10]={'\0'};
char otro[10]="";
```

Ambos arreglos son de tamaño 10, con todos sus elementos inicializados en `'\0'`.


## Ejemplo de acceso a un elemento del arreglo.

La posición numérica de un elemento de un arreglo se denomina **subíndice**, éste debe ser un entero o una expresión numérica que genere un entero. Si se desea acceder a un elemento de un arreglo usando una expresión, ésta se evalúa primero para generar el subíndice al que se accesará.

Por ejemplo, si las variables `i=4` y `j=1` se usan para acceder al arreglo **v** en el siguiente ejemplo:
```C
v[ i + j * 2 ] = 25;
```

Se evaluará la expresión: `4+1*2 = 6`, por lo que se estaría escribiendo un *25* en la posición 6 del vector.

## Arreglos para acceder a arreglos
Suponga el siguiente fragmento de código:

```C
int v[4]={1,2,3,4};
int g[200]={100,200,300};
g[ v[0]+1 ]++;
```

En la tercer línea de código, se estaría evaluando en primer lugar la expresión `v[0]+1 = 1+1 = 2`, por lo que se accede al elemento del arreglo **g**, `g[2]` y se incrementa su valor en 1, por lo que `g[2]` tomaría como valor: `g[2]=301`


### Ejemplo de acceso a cadenas

Suponga el siguiente fragmento de código:

```C
int i;
int cont=0;
char texto[]="abandonado";
```

Se usará el siguiente ciclo para contar la cantidad de veces que el caracter **'a'** aparece en el arreglo **texto**:

```C
for(i=0; texto[i] != '\0'; i++){
  if(texto[i] == 'a')
    cont++;
}
printf("Número de veces = %d\n", cont);
```

* ¿Qué valor imprimirá?
* Es importante notar que todas las cadenas deben tener el caracter de final de cadena al final, de esta forma se pueden usar instrucciones como:

```C
printf("%s", texto);
puts(texto);
```
para imprimir el contenido de la cadena **texto**.


El no considerar el final de cadena puede llevar a comportamientos *indeterminados* (no deseados).


### Impresión de los elementos de un arreglo.

Si se declara el arreglo de caracteres **texto** de la siguiente forma:
```C
char texto[]= "hola";
```

Se pueden usar algunas  funciones como para imprimir la cadena.

```C
puts(texto);
printf("%s", texto);
```


Si se desea imprimir caracter por caracter, una opción es:

```C
for(i =0; texto[i] != '\0'; i++)
  printf("%d %c\n", i, texto[i]);
```
Esto generaría la impresión del subíndice y el caracter contenido en cada posición (sin mostrar el final de cadena, éste es un caracter no imprimible):

```
0 h
1 0
2 l
3 a
```

Si se desea imprimir al revez elemento a elemento de la cadena:
```C
for(i =0; texto[i] != '\0'; i++);

for(i--  ; i>=0 ; i--)
  printf("%d %c\n", i, texto[i]);
```

El primer ciclo **for** calcula el tamaño de la cadena (la posición del final de cadena). En el segundo ciclo, se regresa una posición (el último caracter) y de ahí se empieza a imprimir.

```
3 a
2 l
1 0
0 h
```

### Cálculo de la longitud de una cadena

Este caso ya se había usado en el siguiente código:

```C
for(i =0; texto[i] != '\0'; i++);
```

Al terminar el ciclo, i quedará con la posición del final de cadena que corresponde con la longitud de la cadena.

El código anterior puede verse como:

```C
for(i =0; texto[i] != '\0'; i++){ }
```

Nota:
* Debe tener cuidado al usar el **for** con **;** después de él. Por ejemplo, un código como:

```C
for(i =0; texto[i] != '\0'; i++);{ 
   /*   codigo */
}
```

Siempre ejecutaría el código entre las llaves una vez, y no las veces que podría ser la intensión, debido a que el código anterior puede verse como:

```C
for(i =0; texto[i] != '\0'; i++){
}
{ 
   /*   codigo */
}
```


## Ejemplo 01: Lectura de elementos en un vector. Y calculo del promedio.

Suponga que se tiene un problema en donde se indica al inicio cuántos elementos se leerán y se desea imprimir todos  los elementos y el promedio. Suponga que los valores numéricos introducidos son de tipo real.

```C
#include <stdio.h>

int main(){
  int n, i;
  double datos[100], suma=0;
  //cuántos elementos
  scanf("%d", &n); 

  //ciclo para lectura de los datos.
  for(i=0; i<n ; i++){
    scanf("%lf", &datos[i]);
  }
  
  //ciclo para mostrar los datos.
  for(i=0; i<n ; i++){
    printf("%0.2lf\n", datos[i]);
  }
  
  //ciclo para calcular la suma de todos los elementos.
  for(i=0; i<n ; i++){
     suma += datos[i];
  }
  //mostrar promedio
  printf("%.2lf", suma/n);
  
  return 0;
}
```

Note que el ciclo para la lectura de los datos accesa a las direcciones requeridas por el **scanf** con el **&** antes de la variable y su subíndice. 

Para la impresión de los datos se usa únicamente el subíndice y el nombre de la variable sin el **&**. 

El ciclo para calcular la suma podría escribirse también de otras formas más abreviadas, una de ellas puede ser:


```C
  for(i=0; i<n ; suma+=datos[i],  i++);
```

O también podría calcularse al mismo tiempo que se imprimen los datos. En este caso la última parte del código podría escribirse como:

```C
  //ciclo para mostrar los datos.
  for(i=0, suma=0; i<n ; suma+=datos[i],  i++){
    printf("%0.2lf\n", datos[i]);
  }

  //mostrar promedio
  printf("%.2lf", suma/n);
```


## Ejemplo 02: Impresión y recorrido sobre los datos de un arreglo 

```C
#include<stdio.h> 
int main () 
{ 
  int A[]={2,-3,4,5,8, 6,7,-4,3,2}, i; 

    //ciclo para recorrer el arreglo e imprimir cada elemento
    for(i=0; i<10; i++)
        printf("A[%d] = %d \n", i, A[i]);

  return 0; 
} 
```

Note que se imprime el índice del elemento dentro del arreglo y su valor.
La ejecución del programa sería:

```
./programa
A[0] = 2 
A[1] = -3 
A[2] = 4 
A[3] = 5 
A[4] = 8 
A[5] = 6 
A[6] = 7 
A[7] = -4 
A[8] = 3 
A[9] = 2 
```

## Ejemplo 03: Mostrar y capturar elementos de un arreglo


```C
#include<stdio.h> 
int main () 
{ 
  int A[5]={2,-3}, i; 

    printf("\nValores contenidos en el arreglo\n");
    for(i=0; i<5; i++)
        printf("A[%d] = %d \n", i, A[i]);

    //ciclo para leer los elementos del arreglo
    printf("\nCaptura de cada elemento del arreglo\n");
    for(i=0; i<5; i++)
    {
            printf("A[%d] = ?", i);
            scanf("%d", &A[i]);
    }

    printf("\nValores leídos por teclado\n");
    for(i=0; i<5; i++)
        printf("A[%d] = %d \n", i, A[i]);
  return 0; 
} 
```
En este ejemplo se inicializan 2 elementos, de un arreglo de 5 elementos - acá lo importante es que recuerden que si se inicializa al menos un elemento, el resto se inician por default en cero. Se imprime dicho arreglo para mostrar lo anterior.
Se captura cada uno de los elementos del arreglo. Finalmente se imprimen los valores que sustituyen a los que estaban originalmente almacenados en el arreglo.

```
./programa

Valores contenidos en el arreglo
A[0] = 2 
A[1] = -3 
A[2] = 0 
A[3] = 0 
A[4] = 0 

Captura de cada elemento del arreglo
A[0] = ?9
A[1] = ?2
A[2] = ?-3
A[3] = ?2
A[4] = ?3

Valores leídos por teclado
A[0] = 9 
A[1] = 2 
A[2] = -3 
A[3] = 2 
A[4] = 3 
```

## Ejemplo 04: Impresión de la serie de Fibonacci 
 
```C
#include<stdio.h> 
int main () 
{ 
  int F[50]={1,1}, i; 

    //generación de los elementos de la secuencia
    for(i=2; i<50; i++)
        F[i]=F[i-1]+F[i-2]; 

    for(i=0; i<50; i++)
        printf("F[%d] = %d \n", i, F[i]);

  return 0; 
} 
```

Note que a partir de F[46] existe sobreflujo, debido a que se ha sobrepasado el rango de representación de los números enteros. Considere como ejercicio cambiar el tipo de dato a unsigned long long int e identifique cuántos elementos de la serie pueden representarse.

``` 
$ ./a.out 
F[0] = 1 
F[1] = 1 
F[2] = 2 
F[3] = 3 
F[4] = 5 
F[5] = 8 
F[6] = 13 
F[7] = 21 
F[8] = 34 
F[9] = 55 
F[10] = 89 
F[11] = 144 
F[12] = 233 
F[13] = 377 
F[14] = 610 
F[15] = 987 
F[16] = 1597 
F[17] = 2584 
F[18] = 4181 
F[19] = 6765 
F[20] = 10946 
F[21] = 17711 
F[22] = 28657 
F[23] = 46368 
F[24] = 75025 
F[25] = 121393 
F[26] = 196418 
F[27] = 317811 
F[28] = 514229 
F[29] = 832040 
F[30] = 1346269 
F[31] = 2178309 
F[32] = 3524578 
F[33] = 5702887 
F[34] = 9227465 
F[35] = 14930352 
F[36] = 24157817 
F[37] = 39088169 
F[38] = 63245986 
F[39] = 102334155 
F[40] = 165580141 
F[41] = 267914296 
F[42] = 433494437 
F[43] = 701408733 
F[44] = 1134903170 
F[45] = 1836311903 
F[46] = -1323752223 
F[47] = 512559680 
F[48] = -811192543 
F[49] = -298632863 
```

* ¿Por qué existen valores negativos cuando se están sumando valores positivos únicamente?

## Ejemplo 05: Captura de un arreglo y cálculo de la media aritmética

```C
#include<stdio.h> 
int main () 
{ 
    double A[100], sum=0.0;
    int i, n; 

    printf("Número de elementos del arreglo ... ");
    scanf("%d", &n);
    //ciclo para leer los elementos del arreglo
    printf("\nCaptura de cada elemento del arreglo\n");
    for(i=0; i<n; i++)
    {
        printf("A[%d] = ?", i);
        scanf("%lf", &A[i]);
        sum +=A[i];
    }

    printf("\nValores leídos por teclado\n");
    for(i=0; i<n; i++)
        printf("A[%d] = %.2lf \n", i, A[i]);

    printf("El promedio es %.2lf\n", sum/n);
    return 0; 
}
```


Primero se leyó **n** (que sirve para controlar los ciclos), enseguida se leyeron los **n** números y se almacenaron en el arreglo **A**.
Al mismo tiempo que se van leyendo, se va almacenando la suma de todos los elementos en **sum** - previamente inicializada en 0.
Finalmente, se imprimen todos los valores contenidos en el arreglo y se muestra el promedio.
 

```
$ ./a.out 
Número de elementos del arreglo ... 5

Captura de cada elemento del arreglo
A[0] = ?2
A[1] = ?4
A[2] = ?6
A[3] = ?8
A[4] = ?10

Valores leídos por teclado
A[0] = 2.00 
A[1] = 4.00 
A[2] = 6.00 
A[3] = 8.00 
A[4] = 10.00 
El promedio es 6.00
```

## Ejemplo 06: Detección de intersección de conjuntos 

```C 
/*Supondremos que no hay elementos repetidos en los conjuntos*/
#include<stdio.h> 
int main () 
{ 
    int A[100],  B[100];
    int i,j, nA, nB; 

    printf("Número de elementos del arreglo A ... ");
    scanf("%d", &nA);
    
    printf("\nCaptura de cada elemento del arreglo\n");
    for(i=0; i<nA; i++)
    {
        printf("A[%d] = ?", i);
        scanf("%d", &A[i]);
    }

    printf("Número de elementos del arreglo B ... ");
    scanf("%d", &nB);
    
    printf("\nCaptura de cada elemento del arreglo\n");
    for(i=0; i<nB; i++)
    {
        printf("B[%d] = ?", i);
        scanf("%d", &B[i]);
    }

    //se recorre cualquiera de los 2 arreglos, en este caso A
    for(i=0; i<nA; i++)
    {       
        printf("buscando A[%d] = %d en B\n", i, A[i]);
        //se busca si A[i] coincide con algún elemento de 
        for(j=0; j<nB; j++)
            if(A[i]== B[j])//cuidado con los indices
                printf("%d OK\n", A[i]);
    }
    return 0; 
}
```

Después de capturar los 2 arreglos, es necesario recorrer alguno de los 2, en esta caso A, y buscar para cada elemento en A si hay alguna coincidencia en B, note que para cada elemento de A, es necesario recorrer todos los elementos de B, por ello un segundo ciclo interior.
Problema para entregar:

```C
$ ./a.out 
Número de elementos del arreglo A ... 3

Captura de cada elemento del arreglo
A[0] = ?1
A[1] = ?2
A[2] = ?3
Número de elementos del arreglo B ... 4

Captura de cada elemento del arreglo
B[0] = ?6
B[1] = ?1
B[2] = ?3
B[3] = ?9
buscando A[0] = 1 en B
1 OK
buscando A[1] = 2 en B
buscando A[2] = 3 en B
3 OK
```


Para entregar modifique el código para que muestre la salida como sigue:

```C
$ ./a.out 
Número de elementos del arreglo A ... 3

Captura de cada elemento del arreglo
A[0] = ?1
A[1] = ?2
A[2] = ?3
Número de elementos del arreglo B ... 4

Captura de cada elemento del arreglo
B[0] = ?6
B[1] = ?1
B[2] = ?3
B[3] = ?9

Resultados: 
A = {1, 2, 3}
B = {6, 1, 3, 9}
A int B = {1, 3}
```

Otro ejemplo:

```
$ ./a.out 
Número de elementos del arreglo A ... 3

Captura de cada elemento del arreglo
A[0] = ?1
A[1] = ?2
A[2] = ?3
Número de elementos del arreglo B ... 4

Captura de cada elemento del arreglo
B[0] = ?6
B[1] = ?5
B[2] = ?7
B[3] = ?9

Resultados: 
A = {1, 2, 3}
B = {6, 5, 7, 9}
A int B = { vacío}
```

## Detección de la longitud de una cadena 

```C 
# include <stdio.h>

int main()
{
    char txt[]= "hola mundo";
    int i;
    
    for(i=0; txt[i]!='\0';i++)
             printf("%c", txt[i]);
    printf("\n");
    printf("%d longitud de la cadena\n", i);
    printf("%s\n",txt);
    
    return 0;
}
```



## Concatenar cadenas 

```C 
#include<stdio.h>
int main()
{
    char c1[100],c2[100],c3[200];
    int i,k,band;
    printf("%s:","c1");gets(c1);
    printf("c2:");gets(c2);  
    band=1;
    for(i=0;c1[i]!='\0' && c2[i]!='\0' ;i++)
    {
        if(c1[i]!=c2[i])
        {
            band=0;
            break;
        }
    }
    if(c1[i]!=c2[i])
        band=0;
    if(band==1)
        printf("son iguales\n");
    else
        if(band==0)
            printf("no son iguales\n");

    //concatenacion
    i=0;k=0;
    while(c1[i]!='\0')
        c3[k++]=c1[i++];
    i=0;
    while(c2[i]!='\0')
        c3[k++]=c2[i++];
    c3[k]='\0';
    printf("c1+c2:%s\n",c3);
    return 0;
}
```

algunas pruebas hechas al código

``` 
$ ./a.out 
c1:abc
c2:abd
no son iguales
c1+c2:abcabd
```

```
$ ./a.out 
c1:hola
c2:hoy
no son iguales
c1+c2:holahoy
```

```
$ ./a.out 
c1:ayer
c2:antier
no son iguales
c1+c2:ayerantier
```


## Conversión a mayúsculas/minúsculas 
 
```C
# include <stdio.h>

int main()
{
    //programa que lee palabras
    //se detiene con una palabra vacia
    //imprime la longitud, palabra en mayusculas y minusculas
    char txt[100];
    int i;
    printf("\t\tEscribe algo:  \n\n");
    do
    {
        gets(txt);//es similaral "scanf" diferencias?
        //scanf("%s", txt);//en cadenas de texto no lleva "&"
        for(i=0; txt[i]!='\0';i++)
            printf("%c", txt[i]);
        printf("\n");
        if(i==0)//cadena vacia de longitud cero
            break;
        else
            printf("la longitud es %d \n", i);

        printf("\t\tEl texto en mayuscula es:  \n");
        for(i=0; txt[i]!='\0'; i++)
        {
            if(txt[i]>='a' && txt[i]<='z')
                printf("%c", txt[i]-32);
            else
                printf("%c", txt[i]);
        }
        printf("\n");
        printf("\t\tEl texto en minuscula es: \n");
        for(i=0; txt[i]!='\0'; i++)
        {
            if(txt[i]>='A' && txt[i]<='Z')
                printf("%c", txt[i]+32);
            else
                printf("%c", txt[i]);
        }


    }while(1);

    return 0;
}
```



## Estadísticas de un documento de texto: 
Calcular cuántos caracteres, palabras y líneas hay en un archivo de texto, para esto el sistema operativo tiene el comando wc:

``` 
$ wc texto.txt 
  3  59 382 texto.txt
```

el contenido del archivo texto.txt es el siguiente:
```
Un texto es una composición de signos codificado en un sistema de escritura (como un alfabeto) que forma una unidad de sentido. Su tamaño puede ser variable.

También es texto una composición de caracteres imprimibles (con grafema) generados por un algoritmo de cifrado que, aunque no tienen sentido para cualquier persona, si puede ser descifrado por su destinatario original.
```


* El valor 3 indica el número de líneas 
* 59 el número de palabras 
* 382 el número de caracteres que hay en el archivo (contando los saltos de línea) 

Esta primer versión lee el archivo usango gets, detecta el final del archivo de entrada y cuenta el número de líneas (usando puts imprime también línea a línea el archivo redireccionado)

```C 
#include <stdio.h>

int main()
{
    char txt[10000], nl=0;
    
    while(1)
    {
        gets(txt);

        if(feof(stdin))
            break;
        //numero de lineas
        nl++;
        puts(txt);  
    }
    
    printf("Numero de líneas = %d\n", nl);

    return 0;
}
```

Al código anterior, se le agrega la parte para detectar el número de caracteres 

```C 
#include <stdio.h>

int main()
{
    char txt[10000];
    int i, nl=0, nchar=0;
    
    
    while(1)
    {
        gets(txt);

        if(feof(stdin))
            break;
        //numero de lineas
        nl++;

        //numero de caracteres en cada línea
        for(i=0; txt[i]!='\0'; i++, nchar++);
        //se cuenta el retorno de carro al final de la línea
        nchar++;
            
        puts(txt);  
    }
    
    printf("Numero de líneas = %d\n", nl);

    printf("Numero de chars  = %d\n", nchar);


    return 0;
}
```

En esta última versión ya contamos el número de palabras - procesando línea a línea. 
 

```C
#include <stdio.h>

int main()
{
    char txt[10000];
    int i, nl=0, nchar=0, nword=0, bword;
    
    
    while(1)
    {
        gets(txt);

        if(feof(stdin))
            break;
        //numero de lineas
        nl++;

        //numero de caracteres en cada línea
        for(i=0; txt[i]!='\0'; i++, nchar++);
        //se cuenta el retorno de carro al final de la línea
        nchar++;
            
        //bandera para indicar si estamos sobre una palabra
        //debe inicializarse para cada linea
        bword=0;
        for(i=0; txt[i]!='\0'; i++)
        {
            //si es espacio "no se está" en una palabra
            if(txt[i]==' ')
                bword=0;
            else
            {
                //si se estaba en 0 y se debe poner a 1, significa
                //que es el inicio de una palabra, hay que contarla!
                if(bword==0)
                    nword++;
                bword=1;
            }
        }


        puts(txt);  
    }
    
    printf("Numero de líneas    = %d\n", nl);

    printf("Numero de chars     = %d\n", nchar);

    printf("Numero de palabras  = %d\n", nword);


    return 0;
}
```


Aquí una prueba: 


``` 
$ ./a.out < asigna.c 
#include <stdio.h>
#include <string.h>

int main()
{
	int a , b;

   a = 10;
   b = (a == 1) ? 20: 30;
   printf( "Value of b is %d\n", b );

   b = (a == 10) ? 20: 30;
   printf( "Value of b is %d\n", b );
}
Numero de líneas    = 14
Numero de chars     = 209
Numero de palabras  = 47
```

usando el comando **wc**:

```
$ wc asigna.c 
 14  47 209 asigna.c
```






