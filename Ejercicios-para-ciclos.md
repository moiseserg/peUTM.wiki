#ejercicios propuestos

**Para Entregar**: 2, 11, 16, 17, 20, 21, 25, 26, 28, 31 (en equipos de máx 2)

* **P01.** Calcular la suma de todos los números positivos enteros inferiores o igual a N (N>0) que son múltiplos de 3 o de 5.
```
Ingrese un número: 10

Los números a sumar son:
3
5
6
9
10
la suma es: 33
```
```
Ingrese un número: 7

Los números a sumar son:
3
5
6
la suma es: 14
```


* **P02.** Imprimir los primeros N (N<100) números romanos 

```

Ingrese un número: 6

Los números son
I
II
III
IV
V
```

* **P03.** Calcular el factorial de N
por ejemplo el factorial de 5 se calcula como:
5! = 5*4*3*2*1
```

Ingrese un número: 5

5! = 120
```

```
Ingrese un número: 8

8! = 40320
```

* **P04.** Calcular x<sup>n</sup> usando multiplicaciones. Suponga n entera.
```
./a.out 
8
3
8 ^ 3 = 512 
```

```
./a.out 
8
4
8 ^ 4 = 4096 
```

```
./a.out 
9
3
9 ^ 3 = 729 
```

```
./a.out 
2
8
2 ^ 8 = 256 
```


* **P05.** Calcular el cociente y residuo de la división de dos enteros usando restas.
```
./a.out 
12
5
cociente 2 
Residuo 2 
```


```
./a.out 
3501
4
cociente 875 
Residuo 1 
```


* **P06.** Calcular los factores primos de N
```
./a.out 
120
2 2 2 3 5 
```

```
./a.out 
150
2 3 5 5 
```

```
./a.out 
10000
2 2 2 2 5 5 5 5 
```

```
./a.out 
19420
2 2 5 971 
```


* **P07.**     Multiplicación usando sumas
```
./a.out 
8
9
El producto es  72 
```

```
./a.out 
12
25
El producto es  300 
```

```
./a.out 
36
52
El producto es  1872 
```

* **P08.** Secuencia de Collatz

La secuencia se calcula de la siguiente manera, iniciando en n,
si n es impar, el siguiente valor es 3n
si n es par, el siguiente valor es n/2

detenerse cuando n sea 1

por ejemplo n=5 
por ser impar el siguiente valor es 3*5 + 1 = 16
16 es par por lo tanto el siguiente valor es 8,
8 es par entonces el siguiente valor es 4
4 es par entonces el siguiente valor es 2
2 es par entonces el siguiente valor es 1
1 --- ALTO

```
./a.out 
9
9 28 14 7 22 11 34 17 52 26 13 40 20 10 5 16 8 4 2 1 
```

```
./a.out 
17
17 52 26 13 40 20 10 5 16 8 4 2 1 
```

```
./a.out 
5
5 16 8 4 2 1 
```

```
./a.out 
22
22 11 34 17 52 26 13 40 20 10 5 16 8 4 2 1 
```

```
./a.out 
19
19 58 29 88 44 22 11 34 17 52 26 13 40 20 10 5 16 8 4 2 1 
```

```
./a.out 
29
29 88 44 22 11 34 17 52 26 13 40 20 10 5 16 8 4 2 1 
```

```
./a.out 
101
101 304 152 76 38 19 58 29 88 44 22 11 34 17 52 26 13 40 20 10 5 16 8 4 2 1 
```

* **P09.** Dibujar un triángulo de *'s usando ciclos anidados de n a 1:
```
./a.out 
9
*********
********
*******
******
*****
****
***
**
*
```


```
./a.out 
5
*****
****
***
**
*
```


```
./a.out 
15          
***************
**************
*************
************
***********
**********
*********
********
*******
******
*****
****
***
**
*
```



* **P10.** Dibujar un triángulo de *'s usando ciclos anidados de 1 a n:

```
 ./a.out 
15
*
**
***
****
*****
******
*******
********
*********
**********
***********
************
*************
**************
***************
```



```
 ./a.out 
8
*
**
***
****
*****
******
*******
********
 ./a.out 
3
*
**
***
```

* **P11.**  Dibujar un rombo usando ciclos anidados
```
 ./a.out 
15
       *
      ***
     *****
    *******
   *********
  ***********
 *************
***************
 *************
  ***********
   *********
    *******
     *****
      ***
       *
```

```
 ./a.out 
9
    *
   ***
  *****
 *******
*********
 *******
  *****
   ***
    *
```


```
 ./a.out 
27
             *
            ***
           *****
          *******
         *********
        ***********
       *************
      ***************
     *****************
    *******************
   *********************
  ***********************
 *************************
***************************
 *************************
  ***********************
   *********************
    *******************
     *****************
      ***************
       *************
        ***********
         *********
          *******
           *****
            ***
             *
```
* **P12.**  Espacio + Triángulo
```
  ./a.out 
15
***************
 **************
  *************
   ************
    ***********
     **********
      *********
       ********
        *******
         ******
          *****
           ****
            ***
             **
              *
 ./a.out 
9
*********
 ********
  *******
   ******
    *****
     ****
      ***
       **
        *
 ./a.out 
6
******
 *****
  ****
   ***
    **
     *
```


* **P13.**  Espacio  + Triangulo (v 2) 
```
 $ ./a.out 
12
           *
          **
         ***
        ****
       *****
      ******
     *******
    ********
   *********
  **********
 ***********
************
$ ./a.out 
8
       *
      **
     ***
    ****
   *****
  ******
 *******
********
$ ./a.out 
4
   *
  **
 ***
****
$ ./a.out 
25
                        *
                       **
                      ***
                     ****
                    *****
                   ******
                  *******
                 ********
                *********
               **********
              ***********
             ************
            *************
           **************
          ***************
         ****************
        *****************
       ******************
      *******************
     ********************
    *********************
   **********************
  ***********************
 ************************
*************************
```


* **P14.** Tablero de ajedrez de m x n
```
 ./a.out 
10
-*-*-*-*-*
*-*-*-*-*-
-*-*-*-*-*
*-*-*-*-*-
-*-*-*-*-*
*-*-*-*-*-
-*-*-*-*-*
*-*-*-*-*-
-*-*-*-*-*
*-*-*-*-*-
./a.out 
6
-*-*-*
*-*-*-
-*-*-*
*-*-*-
-*-*-*
*-*-*-
```


* **P15.**   Rombo vacío
```
  ./a.out 
11
     *
    * *
   *   *
  *     *
 *       *
*         *
 *       *
  *     *
   *   *
    * *
     *
 ./a.out 
5
  *
 * *
*   *
 * *
  *
 ./a.out 
9
    *
   * *
  *   *
 *     *
*       *
 *     *
  *   *
   * *
    *
```

* **P16.**  Línea de rombos
```
  ./a.out 
Dame el tamaño del rombo (impar>0) 1
Dame de rombos en la fila 9
*********
 ./a.out 
Dame el tamaño del rombo (impar>0) 9
Dame de rombos en la fila 5
    *        *        *        *        *
   ***      ***      ***      ***      ***
  *****    *****    *****    *****    *****
 *******  *******  *******  *******  *******
*********************************************
 *******  *******  *******  *******  *******
  *****    *****    *****    *****    *****
   ***      ***      ***      ***      ***
    *        *        *        *        *
 ./a.out 
Dame el tamaño del rombo (impar>0) 15
Dame de rombos en la fila 3
       *              *              *
      ***            ***            ***
     *****          *****          *****
    *******        *******        *******
   *********      *********      *********
  ***********    ***********    ***********
 *************  *************  *************
*********************************************
 *************  *************  *************
  ***********    ***********    ***********
   *********      *********      *********
    *******        *******        *******
     *****          *****          *****
      ***            ***            ***
       *              *              *
```


* **P17.** Matriz de Rombos

```
  ./a.out 
Dame el tamaño del rombo (impar>0) 9
Dame el numero de filas  3
Dame el columnas 4
    *        *        *        *
   ***      ***      ***      ***
  *****    *****    *****    *****
 *******  *******  *******  *******
************************************
 *******  *******  *******  *******
  *****    *****    *****    *****
   ***      ***      ***      ***
    *        *        *        *
    *        *        *        *
   ***      ***      ***      ***
  *****    *****    *****    *****
 *******  *******  *******  *******
************************************
 *******  *******  *******  *******
  *****    *****    *****    *****
   ***      ***      ***      ***
    *        *        *        *
    *        *        *        *
   ***      ***      ***      ***
  *****    *****    *****    *****
 *******  *******  *******  *******
************************************
 *******  *******  *******  *******
  *****    *****    *****    *****
   ***      ***      ***      ***
    *        *        *        *
 ./a.out 
Dame el tamaño del rombo (impar>0) 5
Dame el numero de filas  9
Dame el columnas 2
  *    *
 ***  ***
**********
 ***  ***
  *    *
  *    *
 ***  ***
**********
 ***  ***
  *    *
  *    *
 ***  ***
**********
 ***  ***
  *    *
  *    *
 ***  ***
**********
 ***  ***
  *    *
  *    *
 ***  ***
**********
 ***  ***
  *    *
  *    *
 ***  ***
**********
 ***  ***
  *    *
  *    *
 ***  ***
**********
 ***  ***
  *    *
  *    *
 ***  ***
**********
 ***  ***
  *    *
  *    *
 ***  ***
**********
 ***  ***
  *    *
```



* **P18.** Cuadrado con rombo vacío 
``` 
./a.out 
15
***************
******* *******
******   ******
*****     *****
****       ****
***         ***
**           **
*             *
**           **
***         ***
****       ****
*****     *****
******   ******
******* *******
***************
./a.out 
9
*********
**** ****
***   ***
**     **
*       *
**     **
***   ***
**** ****
*********
./a.out 
19
*******************
********* *********
********   ********
*******     *******
******       ******
*****         *****
****           ****
***             ***
**               **
*                 *
**               **
***             ***
****           ****
*****         *****
******       ******
*******     *******
********   ********
********* *********
*******************
```


* **P19.** Triángulo vacío 

``` 
./a.out 
16
****************
 *             *
  *            *
   *           *
    *          *
     *         *
      *        *
       *       *
        *      *
         *     *
          *    *
           *   *
            *  *
             * *
              **
               *
./a.out 
10
**********
 *       *
  *      *
   *     *
    *    *
     *   *
      *  *
       * *
        **
         *
./a.out 
3
***
 **
  *
```



* **P20.** Serie  de números  en tríangulo

```
./a.out 
Dame un número  5
  1
  2  3
  4  5  6
  7  8  9 10
 11 12 13 14 15
./a.out 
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

./a.out 
Dame un número  11
  1
  2  3
  4  5  6
  7  8  9 10
 11 12 13 14 15
 16 17 18 19 20 21
 22 23 24 25 26 27 28
 29 30 31 32 33 34 35 36
 37 38 39 40 41 42 43 44 45
 46 47 48 49 50 51 52 53 54 55
 56 57 58 59 60 61 62 63 64 65 66
```




* **P21.** Serie de números en triángulo (orden inverso)

 ```
$ ./a.out 
Dame un número  9
  1
  3  2
  6  5  4
 10  9  8  7
 15 14 13 12 11
 21 20 19 18 17 16
 28 27 26 25 24 23 22
 36 35 34 33 32 31 30 29
 45 44 43 42 41 40 39 38 37
$ ./a.out 
Dame un número  6
  1
  3  2
  6  5  4
 10  9  8  7
 15 14 13 12 11
 21 20 19 18 17 16
$ ./a.out 
Dame un número  12
  1
  3  2
  6  5  4
 10  9  8  7
 15 14 13 12 11
 21 20 19 18 17 16
 28 27 26 25 24 23 22
 36 35 34 33 32 31 30 29
 45 44 43 42 41 40 39 38 37
 55 54 53 52 51 50 49 48 47 46
 66 65 64 63 62 61 60 59 58 57 56
 78 77 76 75 74 73 72 71 70 69 68 67
```



* **P22.** Invertir un número usando módulos y divisiones 
```
 
./a.out 
123456789
9 8 7 6 5 4 3 2 1 

./a.out 
25487
7 8 4 5 2 

./a.out 
15236478952
7 4 6 3 8 4 7 4 1 2 
```


* **P23.** Suma de dígitos de un número hasta obtener un dígito 
 ```

./a.out 
Dame un número  123456789
Valores temporales: 45 9 
sol: 9
./a.out 
Dame un número  123456999
Valores temporales: 48 12 3 
sol: 3
./a.out 
Dame un número  9999999999
Valores temporales: 46 10 1 
sol: 1
```




* **P24.** Cambio de un cajero automático 
 
```
 ./a.out 
dame el monto del retiro (multiplo de 50)   2750
 1 billetes de  1000
 2 billetes de  500
 2 billetes de  200
 2 billetes de  100
 3 billetes de  50
 g++-4.2 plantilla.c 
 ./a.out 
dame el monto del retiro (multiplo de 50)   2750
 1 billetes de   1000
 2 billetes de    500
 2 billetes de    200
 2 billetes de    100
 3 billetes de     50
 ./a.out 
dame el monto del retiro (multiplo de 50)   3500
 2 billetes de   1000
 2 billetes de    500
 1 billetes de    200
 2 billetes de    100
 2 billetes de     50
 ./a.out 
dame el monto del retiro (multiplo de 50)   3400
 2 billetes de   1000
 1 billetes de    500
 3 billetes de    200
 2 billetes de    100
 2 billetes de     50
 ./a.out 
dame el monto del retiro (multiplo de 50)   3350
 2 billetes de   1000
 1 billetes de    500
 3 billetes de    200
 1 billetes de    100
 3 billetes de     50
```


* **P25.** Convertir un texto de minúsculas a mayúsculas 
 
```
$ more entrada.txt 
El proyecto GNU fue iniciado por Richard Stallman con el objetivo de crear un sistema operativo completamente libre: el sistema GNU . El 27 de septiembre de 
1983 se anunció públicamente el proyecto por primera vez en el grupo de noticias net.unix-wizards. Al anuncio original, siguieron otros ensayos escritos por 
Richard Stallman como el "Manifiesto GNU", que establecieron sus motivaciones para realizar el proyecto GNU, entre las que destaca "volver al espíritu de coo
peración que prevaleció en los tiempos iniciales de la comunidad de usuarios de computadoras".

 Historia

UNIX es un Sistema Operativo no libre muy popular, porque está basado en una arquitectura que ha demostrado ser técnicamente estable. El sistema GNU fue dise
ñado para ser totalmente compatible con UNIX. El hecho de ser compatible con la arquitectura de UNIX implica que GNU esté compuesto de pequeñas piezas indivi
duales de software, muchas de las cuales ya estaban disponibles, como el sistema de edición de textos TeX y el sistema gráfico X Window, que pudieron ser ada
ptados y reutilizados; otros en cambio tuvieron que ser reescritos.

Para asegurar que el software GNU permaneciera libre para que todos los usuarios pudieran "ejecutarlo, copiarlo, modificarlo y distribuirlo", el proyecto deb
ía ser liberado bajo una licencia diseñada para garantizar esos derechos al tiempo que evitase restricciones posteriores de los mismos. La idea se conoce en 
Inglés como copyleft -'copia permitida'- (en clara oposición a copyright -'derecho de copia'-), y está contenida en la Licencia General Pública de GNU (GPL).


$ ./a.out <entrada.txt 
EL PROYECTO GNU FUE INICIADO POR RICHARD STALLMAN CON EL OBJETIVO DE CREAR UN SISTEMA OPERATIVO COMPLETAMENTE LIBRE: EL SISTEMA GNU . EL 27 DE SEPTIEMBRE DE 1983 SE ANUNCIó PúBLICAMENTE EL PROYECTO POR PRIMERA VEZ EN EL GRUPO DE NOTICIAS NET.UNIX-WIZARDS. AL ANUNCIO ORIGINAL, SIGUIERON OTROS ENSAYOS ESCRITOS POR RICHARD STALLMAN COMO EL "MANIFIESTO GNU", QUE ESTABLECIERON SUS MOTIVACIONES PARA REALIZAR EL PROYECTO GNU, ENTRE LAS QUE DESTACA "VOLVER AL ESPíRITU DE COOPERACIóN QUE PREVALECIó EN LOS TIEMPOS INICIALES DE LA COMUNIDAD DE USUARIOS DE COMPUTADORAS".

 HISTORIA

UNIX ES UN SISTEMA OPERATIVO NO LIBRE MUY POPULAR, PORQUE ESTá BASADO EN UNA ARQUITECTURA QUE HA DEMOSTRADO SER TéCNICAMENTE ESTABLE. EL SISTEMA GNU FUE DISEñADO PARA SER TOTALMENTE COMPATIBLE CON UNIX. EL HECHO DE SER COMPATIBLE CON LA ARQUITECTURA DE UNIX IMPLICA QUE GNU ESTé COMPUESTO DE PEQUEñAS PIEZAS INDIVIDUALES DE SOFTWARE, MUCHAS DE LAS CUALES YA ESTABAN DISPONIBLES, COMO EL SISTEMA DE EDICIóN DE TEXTOS TEX Y EL SISTEMA GRáFICO X WINDOW, QUE PUDIERON SER ADAPTADOS Y REUTILIZADOS; OTROS EN CAMBIO TUVIERON QUE SER REESCRITOS.

PARA ASEGURAR QUE EL SOFTWARE GNU PERMANECIERA LIBRE PARA QUE TODOS LOS USUARIOS PUDIERAN "EJECUTARLO, COPIARLO, MODIFICARLO Y DISTRIBUIRLO", EL PROYECTO DEBíA SER LIBERADO BAJO UNA LICENCIA DISEñADA PARA GARANTIZAR ESOS DERECHOS AL TIEMPO QUE EVITASE RESTRICCIONES POSTERIORES DE LOS MISMOS. LA IDEA SE CONOCE EN INGLéS COMO COPYLEFT -'COPIA PERMITIDA'- (EN CLARA OPOSICIóN A COPYRIGHT -'DERECHO DE COPIA'-), Y ESTá CONTENIDA EN LA LICENCIA GENERAL PúBLICA DE GNU (GPL).
```





* **P26.** Mostrar las vocales de un texto 
dado un archivo de entrada, en el ejemplo es "entrada.txt", para cada línea deben imprimir las vocales
 
```

$ more entrada.txt 
El proyecto GNU fue iniciado por Richard Stallman con el objetivo de crear un sistema operativo completamente libre: el sistema GNU . El 27 de septiembre de 1983 se anunció públicamente el proyecto por primera vez en el grupo de noticias net.unix-wizards. Al anuncio original, siguieron otros ensayos escritos por Richard Stallman como el "Manifiesto GNU", que establecieron sus motivaciones para realizar el proyecto GNU, entre las que destaca "volver al espíritu de cooperación que prevaleció en los tiempos iniciales de la comunidad de usuarios de computadoras".

 Historia

UNIX es un Sistema Operativo no libre muy popular, porque está basado en una arquitectura que ha demostrado ser técnicamente estable. El sistema GNU fue diseñado para ser totalmente compatible con UNIX. El hecho de ser compatible con la arquitectura de UNIX implica que GNU esté compuesto de pequeñas piezas individuales de software, muchas de las cuales ya estaban disponibles, como el sistema de edición de textos TeX y el sistema gráfico X Window, que pudieron ser adaptados y reutilizados; otros en cambio tuvieron que ser reescritos.

Para asegurar que el software GNU permaneciera libre para que todos los usuarios pudieran "ejecutarlo, copiarlo, modificarlo y distribuirlo", el proyecto debía ser liberado bajo una licencia diseñada para garantizar esos derechos al tiempo que evitase restricciones posteriores de los mismos. La idea se conoce en Inglés como copyleft -'copia permitida'- (en clara oposición a copyright -'derecho de copia'-), y está contenida en la Licencia General Pública de GNU (GPL).

$ ./a.out <entrada.txt 
EoeoUueiiiaooiaaaoeoeioeeauieaoeaiooeaeeieeieaUEeeieeeeauiiaeeeoeooieaeeeuoeoiiaeuiiaAauiooiiaiuieoooeaoeiooiaaaooeaiieoUueeaeieouoiaioeaaeaiaeoeoUeeaueeaaoeaeiueooeaiueeaeieoieoiiiaeeaouiaeuuaioeouaoa

ioia

UIeuieaOeaiooieuouaoueeaaoeuaauieuaueaeoaoeiaeeeaeEieaUueieaoaaeoaeeoaieoUIEeoeeoaieoaauieuaeUIiiaueUeoueoeeueaieaiiiuaeeoaeuaeauaeaeaaioieooeieaeeiieeoeeieaioioueuieoeaaaoeuiiaoooeaiouieoueeeeio

aaaeuaueeoaeUeaeieaieaaueooouuaiouieaeeuaooiaooiiaoiiuioeoeoeaeieaoaouaieiaieaaaaaaiaeoeeoaieoueeiaeeiioeoeioeeoioaieaeooeeIoooeoiaeiiaeaaooiiaoieeoeoiaeoeiaeaieiaeeaiaeU
```



* **P27.** Serie de Letras y números, obtener los primeros N
 
```
$ ./a.out 
10
Az09 Cw16 Et23 Gq30 In47 Kk54 Mh61 Oe78 Qb85 Sy92 
$ ./a.out 
5
Az09 Cw16 Et23 Gq30 In47 
$ ./a.out 
25
Az09 Cw16 Et23 Gq30 In47 Kk54 Mh61 Oe78 Qb85 Sy92 Uv09 Ws16 Yp23 Am30 Cj47 Eg54 Gd61 Ia78 Kx85 Mu92 Or09 Qo16 Sl23 Ui30 Wf47
```


* **P28.** contar los dígitos en un número binario. 
Noten en los ejemplos que el número en binario está invertido, esto es para mayor facilidad,  pero usando corrimientos y máscaras también se puede invertir el número para imprimirlo en forma correcta.
 
```

$ ./a.out 
100
100 00100110000000000000000000000000 tiene 3 unos y 29 ceros 

$ ./a.out 
10
10 01010000000000000000000000000000 tiene 2 unos y 30 ceros 

$ ./a.out 
1024
1024 00000000001000000000000000000000 tiene 1 unos y 31 ceros 

 $ ./a.out 
1001001
1001001 10010100011000101111000000000000 tiene 10 unos y 22 ceros 

$ ./a.out 
2020201
2020201 10010110110010110111100000000000 tiene 13 unos y 19 ceros 

$ ./a.out 
1010101001   
1010101001 10010000110101110010110000111100 tiene 15 unos y 17 ceros 

$ ./a.out 
123456789
123456789 10101000101100111101101011100000 tiene 16 unos y 16 ceros 
```



* **P29.** Obtención de la parte decimal de un número. 

```
$ ./a.out <entrada2.txt 
  1) 0.500000000000
  2) 0.500000000000
  3) 0.500000000000
  4) 0.500000000000
  5) 0.500000000000
  6) 0.100000000000
  7) 0.100000000000
  8) 0.100000000000
  9) 0.100000000000
 10) 0.100000000000
La suma es: 3.000000000000

$ ./a.out <entrada.txt 
  1) 0.119189000000
  2) 0.213903290109
  3) 0.389231893210
  4) -0.490231902310
  5) 0.519023190000
  6) 0.689348934000
  7) -0.790349034000
  8) 0.889043900000
  9) -0.999999999900
 10) 0.000000000000
 11) 0.392390000000
 12) 0.493930000000
 13) 0.393929000013
 14) 0.932920000000
 15) 0.930920000188
 16) -0.399289999157
La suma es: 3.283958272153

$ more entrada.txt 
16
2.119189
2.21390329010923
2.38923189321
-2.49023190231
2.519023190
2.689348934
-2.790349034
2.88904390
-2.9999999999
3.0
1.392390
3349.49393
3203092.393929
15.93292
3902390.93092
-9030990.39929

$ more entrada2.txt 
10
1.5
2.5
3.5
4.5
5.5
6.1
7.1
8.1
9.1
10.1
```





* **P30.** Uso de XOR para encriptamiento


```
$ ./a.out <in.txt > salida.txt 

$ ./a.out <salida.txt >recuperada.txt

$ more in.txt 
x
Hola esta todo bien :D 

atte 

yo

$ more salida.txt 
xr0...X. ^L.X^L...X....XB<Xrr.^L^L.Xrr..r

emmanuel@iec05:~/Projects/pEst/034Encriptar$ more recuperada.txt
x
Hola esta todo bien :D 

atte 

yo


$ ./a.out <in2.txt > salida2.txt 

$ ./a.out <salida2.txt >recuperada2.txt


$ more in2.txt 
Explore the world's first Android-powered phone, the T-Mobile G1.

Need to catch up with your Gmail on the go? That's easy with Gmail on Android. Keep your conversations going, search and find any message, and get notified w
hen a new message arrives. Anywhere, and any time - for free.

    * Get real phone to computer syncronization: Changes on your computer will appear on your phone and vice versa.
    * No need to refresh your inbox: Push email will keep your Gmail up to date at all times.
    * Same useful features and interface that you love on your computer. Use labels, stars and conversation view, just like you're used to.

emmanuel@iec05:~/Projects/pEst/034Encriptar$ more salida2.txt 
E=5)*7 e1- e2*7)!b6e#,761e

emmanuel@iec05:~/Projects/pEst/034Encriptar$ more recuperada2.txt 
Explore the world's first Android-powered phone, the T-Mobile G1.

Need to catch up with your Gmail on the go? That's easy with Gmail on Android. Keep your conversations going, search and find any message, and get notified w
hen a new message arrives. Anywhere, and any time - for free.

    * Get real phone to computer syncronization: Changes on your computer will appear on your phone and vice versa.
    * No need to refresh your inbox: Push email will keep your Gmail up to date at all times.
    * Same useful features and interface that you love on your computer. Use labels, stars and conversation view, just like you're used to.
```




* **P31.** Usando ciclos generar los valores de 1 a 999. Escribir con palabras en español cada uno de los valores.  [archivo de salida](https://github.com/moiseserg/peUTM/blob/e7cdb408bf7682dcc4da3387eafaf395cc848483/funciones/numLetrasSalida.txt)

```
    1: uno
    2: dos
    3: tres
    4: cuatro
    5: cinco
    6: seis
    7: siete
    8: ocho

  995: novecientos noventa y cinco
  996: novecientos noventa y seis
  997: novecientos noventa y siete
  998: novecientos noventa y ocho
  999: novecientos noventa y nueve
```

