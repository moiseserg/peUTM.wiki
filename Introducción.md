# Introducción

El lenguaje de programación C fue creado por Dennis Ritchie entre 1969 y 1973 cuando trabajaba en Bell Laboratories de AT&T junto con Ken Thompson en el diseño del sistema operativo UNIX. C fue creado para poder escribir dicho sistema operativo en un lenguaje de alto nivel, independiente del hardware donde se ejecutara.


Contar con un lenguaje de alto nivel permitió el avance de los sistemas operativos, ya que el mismo código podía ser utilizado en las distintas plataformas, propiciando la reutilización de código y reduciendo los tiempos de desarrollo. Así es que los sistemas operativos basados en UNIX, el sistema BSD, el sistema GNU/Linux y muchos otros fueron desarrollados en C.

Además, con el paso del tiempo se han desarrollado cientos de bibliotecas que permiten a los programadores de C utilizar el código desarrollado por otros para la realización de tareas comunes. Esto, a su vez, ha propiciado el desarrollo de aplicaciones en lenguaje C (Fuente: [wikipedia](https://es.wikibooks.org/wiki/Programaci%C3%B3n_en_C/Historia_de_C) ).

Tabla de contenido

* [Entrada / salida en C](#entrada--salida-en-c)
* [Tipos de datos](#tipos-de-datos)
* [Operadores](#operadores)


## Entrada / salida en C

### Salida
Muestra el mensaje **Mensaje a imprmir** en pantalla

```C
printf("Mensaje a imprimir");
```


Se pueden usar caracteres especiales como:


==Table of escape sequences==
The following escape sequences are defined in standard C. This table also shows the values they map to in [[ASCII]]. However, these escape sequences can be used on any system with a C compiler, and may map to different values if the system does not use a character encoding based on ASCII.
{| class="wikitable sortable"
|-
! Escape sequence !! Hex value in ASCII !! Character represented
|-
| <tt>\a</tt> || 07 || [[Bell character|Alert (Beep, Bell)]] (added in C89)<ref name="Rationale_2003_C">{{cite web |title=Rationale for International Standard - Programming Languages - C |version=5.10 |date=April 2003 |url=http://www.open-std.org/jtc1/sc22/wg14/www/C99RationaleV5.10.pdf |access-date=2010-10-17 |dead-url=no |archive-url=https://web.archive.org/web/20160606072228/http://www.open-std.org/jtc1/sc22/wg14/www/C99RationaleV5.10.pdf |archive-date=2016-06-06}}</ref>
|-
| <tt>\b</tt> || 08 || [[Backspace]]
|-
| <tt>\f</tt> || 0C || [[Formfeed]]
|-
| <tt>\n</tt> || 0A || [[Newline]] (Line Feed); see notes below
|-
| <tt>\r</tt> || 0D || [[Carriage return|Carriage Return]]
|-
| <tt>\t</tt> || 09 || [[Tab key|Horizontal Tab]]
|-
| <tt>\v</tt> || 0B || [[Tab key|Vertical Tab]]
|-
| <tt>\\</tt> || 5C || [[Backslash]]
|-
| <tt>\'</tt> || 27 || [[Apostrophe|Single quotation mark]]
|-
| <tt>\"</tt> || 22 || Double [[quotation mark]]
|-
| <tt>\?</tt> || 3F || [[Question mark]]
|-
| <tt>\''nnn''</tt>{{Ref|Note1|note 1}} || any || The byte whose numerical value is given by ''nnn'' interpreted as an [[octal]] number
|-
| <tt>\x''hh…''</tt> || any || The byte whose numerical value is given by ''hh…'' interpreted as a [[hexadecimal]] number
|}
:Note 1.{{Note|Note1}}There may be one, two, or three [[octal]] numerals ''n'' present; see the Notes section below.

### Entrada 

La función *scanf* regresa en un entero el número de datos de entrada leídos, que puede ser menor que la cantidad de parámetros recibidos por referencia (incuso 0), en el caso de un error de asignación. 

Si un error de entrada ocurre antes de cualquier conversión, la función fscanf retorna la constante EOF.



## Tipos de datos



## Operadores




