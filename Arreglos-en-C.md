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

```
int v[7];
char letras[4];
```

Las siguientes declaraciones de arreglos inicializan su contenido:
```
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

```
unsigned int v[7]={1, 3}, x, y[5];
```

## Inicialización de cadenas

Los arreglos de elementos tipo *char* se usan para procesar texto. La siguiente inicialización:

```
char palabra[7]="hola";
```

Es equivalente a:

```
char palabra[7]={'h', 'o', 'l','a', '\0'};
```
Note:
* En el primer ejemplo se usan comillas dobles: **"**


## Ejemplo de acceso a un elemento del arreglo.


La posición numérica que se encuentra entre corchetes se denomina, de manera formal, subíndice. Un
subíndice debe ser un entero o una expresión entera. Si un programa utiliza una expresión como subíndice,
entonces la expresión es evaluada para determinar el subíndice. Por ejemplo, si a = 5 y b = 6, entonces la
instrucción
c[ a + b ] +=2;


Ejemplo 

