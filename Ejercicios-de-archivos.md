* **1** Hacer un programa para leer desde un archivo de texto el siguiente conjunto de datos y mostrar los datos en pantalla. Usar una estructura (F) para almacenar las cuatro propiedades de cada flor.

|Ancho sépalo| Alto sépalo | Ancho Pétalo | Alto Pétalo| Tipo |
| --- | --- | --- | --- | --- |
|4.8|3.0|1.4|0.3|s|
|5.1|3.8|1.6|0.2|s|
|4.6|3.2|1.4|0.2|s|
|5.3|3.7|1.5|0.2|s|
|7.0|3.2|4.7|1.4|v|
|6.4|3.2|4.5|1.5|v|
|6.9|3.1|4.9|1.5|v|
|5.5|2.3|4.0|1.3|v|
|6.3|3.3|6.0|2.5|a|
|5.8|2.7|5.1|1.9|a|
|7.1|3.0|5.9|2.1|a|
|6.3|2.9|5.6|1.8|a|

[Archivo ](https://github.com/moiseserg/peUTM/blob/master/archivos/iris.in)

* s = Iris Setosa 
* v = Iris Versicolour 
* a = Iris Virginica

* **2** Hacer una función para guardar en un archivo binario los datos extraídos del archivo del problema 1.

* **3** Crear un programa que lea el archivo binario del problema 2 y lo almacene en un vector de estructuras definidas en el problema 1.

 * Hacer una función que abra el archivo binario y regrese un vector de datos tipo F.

 * Hacer una función para imprimir todos los elementos de un vector de tipo F. 

 * Modifique el _main_ para recibir 4 valores como parámetros y los almacene en variables de tipo real (punto flotante).

 * Escriba una función para calcular la distancia euclidiana entre 2 elementos de tipo F. Use la siguiente fórmula:
![dist euclideana](https://github.com/moiseserg/peUTM/blob/master/images/euclideanDistance.png)

 * Asuma que los 4 valores corresponden a una consulta, deberá clasificar los datos de entrada. En otras palabras indique a qué elemento del vector de flores se parece más (cuya distancia es menor).


