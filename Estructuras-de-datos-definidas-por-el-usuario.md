Ejercicios


 

***

* **1.** Identifica los errores (si los hay) en las siguientes declaraciones.
 
      A.   ```struct point ( double x, y ) ```

      B.    ```struct point { double x, double y }; ```

        C.    ```struct point { double x; double y } ```

        D.    ```struct point { double x; double y; }; ```

        E.    ```struct point { double x; double y; } ```



***

* **2.**  Identifica los errores (si los hay) en las siguientes declaraciones.
 
 
        A.   ```struct point ( double x, y ) ```

        B.    ```struct point { double x, double y }; ```

        C.    ```struct point { double x; double y } ```

        D.    ```struct point { double x; double y; }; ```

        E.    ```struct point { double x; double y; } ```


***

* 3. ¿Qué diferencia existe entre los siguientes programas?

A.
```C
#include <stdio.h>
struct point { double x; double y; };
int main(void) {
   struct point test;
   test.x = .25; test.y = .75;
   printf("[%f %f]\n", test.x, test.y);
   return 0;
}
```

B.  
```C 
#include <stdio.h>
typedef struct { double x; double y; } Point;
int main(void) {
   Point test;
   test.x = .25; test.y = .75;
   printf("[%f %f]\n", test.x, test.y);
   return 0;
}
```

C.
```C 
#include <stdio.h>
typedef struct { double x; double y; } Point;
int main(void) {
   Point test = {.25, .75};
   printf("[%f %f]\n", test.x, test.y);
   return 0;
}
```


***


* 4. Escribe el prototipo y una implementación para la función POINTshow(??) de tal forma que tenga un comportamiento equivalente a los programas del ejercicio anterior.

```C 
#include <stdio.h>
typedef struct { double x; double y; } Point;
int main(void) {
  Point test = {.25, .75};
  POINTshow(test);
  return 0;
}
```  


***


* 5. Escribir una implementación de una función POINTdist () que calcule la distancia euclidiana entre dos puntos.

***

* 6. Escribir una implementación de una función POINTeq () que devuelve 1 si   Los dos puntos son "iguales"; Y 0 en caso contrario. Cuando se trabaja con datos de tipo punto flotante no tiene mucho sentido probar la igualdad exacta; en lugar de esto comprueba si la distancia entre los puntos es menor que 0.000001.

***

*  7. Defina un tipo **Rect** para rectángulos que son paralelos a los ejes en un
    Sistema de coordenadas Cartesianas. Representa un rectángulo por los puntos definidos por su parte inferior izquierda superior derecho usando el tipo de punto del problema anterior.

***

*  8. Escribe una función RECTarea () que calcula el área de un rectángulo. Debe recibir un elemento de tipo **Rect**.
 

***

*  9. Escribe una función que devuelve 1 si un punto cae dentro de un rectángulo, 0 en caso contrario. Utilizar los tipos Punto y Rectángulo anteriores.

***

* 10. Escriba una función que devuelva 1 si el primer rectángulo está completamente contenido dentro del segundo rectángulo, y 0 en caso contrario. Sugerencia: compruebe si los extremos inferior izquierdo y superior derecho del primer rectángulo caen dentro del segundo rectángulo.

***

* 11. Escriba un programa que lea en una lista de puntos (dados por sus **x** y   **y**) y determina el par que es el más alejado.
    _Sugerencia_: guardarlos en una matriz y utilizar la función POINTdist ().


[Referecia](http://www.cs.princeton.edu/courses/archive/fall02/cos126/exercises.html)