Ejercicios



***

* Identifica los errores (si los hay) en las siguientes declaraciones.
 
        A.   struct point ( double x, y )
        B.   struct point { double x, double y };
        C.   struct point { double x; double y }
        D.   struct point { double x; double y; };
        E.   struct point { double x; double y; }

***


* Identifica los errores (si los hay) en las siguientes declaraciones.
 
        A.   typedef struct { double x; double y } Point;
        B.   typedef { double x; double y; } Point;
        C.   typedef struct { double x; double y; };
        D.   typedef struct { double x; double y; } Point;


***

* ¿Qué diferencia existe entre los siguientes programas?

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


Escribe el prototipo y una implementación para la función POINTshow(??) de tal forma que tenga un comportamiento equivalente a los programas del ejercicio anterior.

```C 
#include <stdio.h>
typedef struct { double x; double y; } Point;
int main(void) {
  Point test = {.25, .75};
  POINTshow(test);
  return 0;
}
```  