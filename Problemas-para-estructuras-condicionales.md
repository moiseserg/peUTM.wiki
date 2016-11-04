# Problemas propuestos para reforzar lo visto en clase




**P01.** Ingresar un número y decir si es par o impar
Ingrese un número: 5

```
5 es impar
```

**P02.** Ingresar un número (suponer que está en el rango de 0 a 15) e imprimir su valor en hexadecimal usando printf("%c", ???); aprovechando su codificación ASCII
Ingrese un número: 15

```
15 en Hexadecimal es F
```


**P03.** Obtener el mayor de 3 números (tipo double) ingresados por teclado.

```
Ingrese un número: 4
Ingrese otro número: 15
Ingrese otro número: 1
```

El mayor es 15

**P04.** Leer 3 números (tipo double) e imprimirlos ordenados
```
Ingrese un número: 4.3
Ingrese otro número: -5.15
Ingrese otro número: 10

Ordenados, los números son:  10.000  4.300 -5.150
```

**P05.** Leer dos horas en el formato HH:MM:SS e imprimir la suma correspondiente. Para las horas no es necesario imprimirlas en el rango de 0 a 23, es decir si la suma da más de 23 imprimirla como tal.

```
Ingrese una hora: 02:25:30
Ingrese una hora: 02:25:30

La suma es: 04:51:00
```


**P06.**  leer un número entre 1 y 99, y mostrar su equivalente en Romano
Ingrese un número: 23

```
23 en romano es XXIII
```


**P07.** Leer un número en base 10 e imprimirlo en base 4 usando operadores de bits y corrimientos.
Ingrese un número: 27

```
27 en base 4 es 123
```


**P08.** Leer un número en base 10 e imprimirlo en base 32 usando operadores de bits y corrimientos.
```
Ingrese un número: 16

16 en base 32 es G
```
Aquí unos valores de ejemplo  para que prueben 
```
2 (base 32)=  2 (base 10)
9 (base 32)=  9 (base 10)
A (base 32)=  10 (base 10)
P (base 32)=  25 (base 10)
V (base 32)=  31 (base 10)
10 (base 32)=  32 (base 10)
1V (base 32)=  63 (base 10)
20 (base 32)=  64 (base 10)
3V (base 32)=  127 (base 10)
40 (base 32)=  128 (base 10)
FV (base 32)=  511 (base 10)
G0 (base 32)=  512 (base 10)
100 (base 32)=  1024 (base 10)
VV (base 32)=  1023 (base 10)
6C4 (base 32)=  6532 (base 10)
6QB (base 32)=  6987 (base 10)
3OI0 (base 32)=  123456 (base 10)
U3CR (base 32)=  986523 (base 10)
15LR1 (base 32)=  1234785 (base 10)
T38M (base 32)=  953622 (base 10)
```


**P09.** Leer 3 valores enteros e indicar si dichos valores corresponden a los lados de un triángulo escaleno, isosceles o equilatero. En caso de no poder corresponder a ninguno, imprimir inválido.
```
Ingrese tres valores: 5 3 5

Es un tríangulo isósceles!
```

[UVA 11479 - Is this the easiest problem?](https://uva.onlinejudge.org/index.php?option=onlinejudge&page=show_problem&problem=2474)




**P10.** Leer 3 números por teclado: a,b y c  mismos que corresponden a los coeficientes de una equación cuadrática de 2 grado. A partir de estos datos imprimir cualesquiera de los 3 casos: 
*  2 raíces en los reales
*  1 raíz 
*  2 raíces en los imaginarios
```
Ingrese a, b y c: 1.0  0.0  -1

Tiene 2 raíces: -1.000 y 1.000
```