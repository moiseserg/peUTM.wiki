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



## Ejemplo de acceso a un elemento del arreglo.

Ejemplo 

