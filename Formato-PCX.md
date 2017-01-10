| Posición	| Bytes |	Significado |
| ------ | ------ | ------ |
|0 |	1|	Identificación: Debe ser 10 (0AH) = archivo PCX   |
|1 |	1|	Versión del fichero PCX:   <br>0 = Versión 2.5    <br>2 = Versión 2.8 con Paleta    <br>3 = Versión 2.8 paleta por defecto    <br>4 = Paintbrush para Windows    <br>5 = Version 3.0 o superior    |
| 2	|1	|Codificación<br>Debe ser 1 = RLE |
| 3	|1	|Bits por Pixel<br>1 - Monocromo<br>4 - 16 colores<br>8 - 256 colores <br>24 - 16.7 millones de colores o truecolor |
|4	|8	|Coordenadas de imagen <br> Xmin, Ymin, Xmax, Ymax (el ancho será Xmax-Xmin+1 y el alto será Ymax-Ymin+1)|
|12	|2|	Resolución horizontal en ppp (puntos por pulgada)|
|14	|2	|Resolución vertical en ppp (puntos por pulgada)|



