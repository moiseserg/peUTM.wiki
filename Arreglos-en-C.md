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








