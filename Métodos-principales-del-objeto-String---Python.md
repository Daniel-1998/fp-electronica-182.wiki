**1.1. Métodos de formato**
***
_**1.1. Convertir a mayúscula la primera letra**_
Método: capitalize()

Retorna: una copia de la cadena con la primera letra en mayúsculas.

>>> cadena = "bienvenido a mi aplicación" 

>>> print cadena.capitalize()

Bienvenido a mi aplicación
***
_**1.2. Convertir una cadena a minúsculas**_
Método: lower()

Retorna: una copia de la cadena en minúsculas.

>>> cadena = "Hola Mundo" 

>>> print cadena.lower()

hola mundo
***
_**1.3. Convertir una cadena a mayúsculas**_
Método: upper()

Retorna: una copia de la cadena en mayúsculas.

>>> cadena = "Hola Mundo" 

>>> print cadena.upper()

HOLA MUNDO
***
_**1.4. Convertir mayúsculas a minúsculas y viceversa**_
Método: swapcase()

Retorna: una copia de la cadena convertidas las mayúsculas en minúsculas y viceversa.

>>> cadena = "Hola Mundo" 

>>> print cadena.swapcase()

hOLA mUNDO
***
_**1.5. Convertir una cadena en Formato Título**_
Método: title()

Retorna: una copia de la cadena convertida.

>>> cadena = "hola mundo" 

>>> print cadena.title()

Hola Mundo
***
_**1.6. Centrar un texto**_
Método: center(longitud[, "caracter de relleno"])

Retorna: una copia de la cadena centrada.

>>> cadena = "bienvenido a mi aplicación".capitalize() 

>>> print cadena.center(50, "=") 

===========Bienvenido a mi aplicación============ 
 
>>> print cadena.center(50, " ") 

           Bienvenido a mi aplicación
***
_**1.7. Alinear texto a la izquierda**_
Método: ljust(longitud[, "caracter de relleno"])

Retorna: una copia de la cadena alineada a la izquierda.

>>> cadena = "bienvenido a mi aplicación".capitalize() 

>>> print cadena.ljust(50, "=")

Bienvenido a mi aplicación=======================
***
_**1.8. Alinear texto a la derecha**_
Método: rjust(longitud[, "caracter de relleno"])

Retorna: una copia de la cadena alineada a la derecha.

>>> cadena = "bienvenido a mi aplicación".capitalize() 

>>> print cadena.rjust(50, "=") 

=======================Bienvenido a mi aplicación
 
>>> print cadena.rjust(50, " ") 

                       Bienvenido a mi aplicación
***
_**1.9. Rellenar un texto anteponiendo ceros**_
Método: zfill(longitud)

Retorna: una copia de la cadena rellena con ceros a la izquierda hasta alcanzar la longitud final indicada.

>>> numero_factura = 1575 

>>> print str(numero_factura).zfill(12) 

000000001575
***
**2.2. Métodos de Búsqueda**

_**2.1. Contar cantidad de apariciones de una subcadena**_
Método: count("subcadena" [, posicion_inicio, posicion_fin])

Retorna: un entero representando la cantidad de apariciones de subcadena dentro de cadena.

>>> cadena = "bienvenido a mi aplicación".capitalize() 

>>> print cadena.count("a") 

3
***
**_2.2. Buscar una subcadena dentro de una cadena_**
Método: find("subcadena" [, posicion_inicio, posicion_fin])

Retorna: un entero representando la posición donde inicia la subcadena dentro de cadena. Si no la encuentra, retorna -1.

>>> cadena = "bienvenido a mi aplicación".capitalize()
 
>>> print cadena.find("mi") 

13 

>>> print cadena.find("mi", 0, 10) 

-1
***
**3.3. Métodos de Validación**
_**3.1. Saber si una cadena comienza con una subcadena determinada**_

Método: startswith("subcadena" [, posicion_inicio, posicion_fin])

Retorna: True o False

>>> cadena = "bienvenido a mi aplicación".capitalize() 

>>> print cadena.startswith("Bienvenido") 

True
 
>>> print cadena.startswith("aplicación") 

False 

>>> print cadena.startswith("aplicación", 16) 

True
***
_**3.2. Saber si una cadena finaliza con una subcadena determinada**_

Método: endswith("subcadena" [, posicion_inicio, posicion_fin])

Retorna: True o False

>>> cadena = "bienvenido a mi aplicación".capitalize() 

>>> print cadena.endswith("aplicación") 

True 

>>> print cadena.endswith("Bienvenido") 

False 

>>> print cadena.endswith("Bienvenido", 0, 10) 

True
***
_**3.3. Saber si una cadena es alfanumérica**_

Método: isalnum()

Retorna: True o False

>>> cadena = "pepegrillo 75" 

>>> print cadena.isalnum() 


False 

>>> cadena = "pepegrillo" 

>>> print cadena.isalnum() 

True 

>>> cadena = "pepegrillo75" 

>>> print cadena.isalnum() 

True
***
_**3.4. Saber si una cadena es alfabética**_

Método: isalpha()

Retorna: True o False

>>> cadena = "pepegrillo 75" 

>>> print cadena.isalpha() 

False 

>>> cadena = "pepegrillo" 

>>> print cadena.isalpha() 

True 

>>> cadena = "pepegrillo75" 

>>> print cadena.isalpha() 

False
***
_**3.5. Saber si una cadena es numérica**_

Método: isdigit()

Retorna: True o False

>>> cadena = "pepegrillo 75" 

>>> print cadena.isdigit() 

False 

>>> cadena = "7584" 

>>> print cadena.isdigit() 

True 

>>> cadena = "75 84" 

>>> print cadena.isdigit() 

False

>>> cadena = "75.84" 

>>> print cadena.isdigit() 

False
***
_**3.6. Saber si una cadena contiene solo minúsculas**_

Método: islower()

Retorna: True o False

>>> cadena = "pepe grillo" 

>>> print cadena.islower() 

True 

>>> cadena = "Pepe Grillo" 

>>> print cadena.islower() 

False 

>>> cadena = "Pepegrillo" 

>>> print cadena.islower() 

False

>>> cadena = "pepegrillo75" 

>>> print cadena.islower()

True
***
**_3.7. Saber si una cadena contiene solo mayúsculas_**

Método: isupper()

Retorna: True o False

>>> cadena = "PEPE GRILLO" 

>>> print cadena.isupper() 

True 

>>> cadena = "Pepe Grillo" 

>>> print cadena.isupper() 

False 

>>> cadena = "Pepegrillo" 

>>> print cadena.isupper() 

False

>>> cadena = "PEPEGRILLO" 

>>> print cadena.isupper() 

True
***
_**3.8. Saber si una cadena contiene solo espacios en blanco**_

Método: isspace()

Retorna: True o False

>>> cadena = "pepe grillo" 

>>> print cadena.isspace() 

False 

>>> cadena = " " 

>>> print cadena.isspace() 

True
***
_**3.9. Saber si una cadena tiene Formato De Título**_

Método: istitle()

Retorna: True o False

>>> cadena = "Pepe Grillo" 

>>> print cadena.istitle() 

True 

>>> cadena = "Pepe grillo" 

>>> print cadena.istitle() 

False
***
**4.4. Métodos de Sustitución**
**_4.1. Dar formato a una cadena, sustituyendo texto dinámicamente_**

Método: format(*args, **kwargs)

Retorna: la cadena formateada.

>>> cadena = "bienvenido a mi aplicación {0}"
 
>>> print cadena.format("en Python") 

bienvenido a mi aplicación en Python 
 
>>> cadena = "Importe bruto: ${0} + IVA: ${1} = Importe neto: {2}" 

>>> print cadena.format(100, 21, 121) 

Importe bruto: $100 + IVA: $21 = Importe neto: 121 
 
>>> cadena = "Importe bruto: ${bruto} + IVA: ${iva} = Importe neto: {neto}" 

>>> print cadena.format(bruto=100, iva=21, neto=121) 

Importe bruto: $100 + IVA: $21 = Importe neto: 121 
 
>>> print cadena.format(bruto=100, iva=100 * 21 / 100, neto=100 * 21 / 100 + 100)

Importe bruto: $100 + IVA: $21 = Importe neto: 121
***
_**4.2. Reemplazar texto en una cadena**_

Método: replace("subcadena a buscar", "subcadena por la cual reemplazar")

Retorna: la cadena reemplazada.

>>> buscar = "nombre apellido" 

>>> reemplazar_por = "Juan Pérez" 

>>> print "Estimado Sr. nombre apellido:".replace(buscar, reemplazar_por) 

Estimado Sr. Juan Pérez:
***
_**4.3. Eliminar caracteres a la izquierda y derecha de una cadena**_

Método: strip(["caracter"])

Retorna: la cadena sustituida.

>>> cadena = "   www.eugeniabahit.com   " 

>>> print cadena.strip()

www.eugeniabahit.com
 
>>> print cadena.strip(' ')

www.eugeniabahit.com
***
_**4.4. Eliminar caracteres a la izquierda de una cadena**_

Método: lstrip(["caracter"])

Retorna: la cadena sustituida.

>>> cadena = "www.eugeniabahit.com" 

>>> print cadena.lstrip("w." )

eugeniabahit.com
 
>>> cadena = "       www.eugeniabahit.com" 

>>> print cadena.lstrip()

www.eugeniabahit.com
***
_**4.5. Eliminar caracteres a la derecha de una cadena**_

Método: rstrip(["caracter"])

Retorna: la cadena sustituida.

>>> cadena = "www.eugeniabahit.com       " 

>>> print cadena.rstrip( )

www.eugeniabahit.com
***
**_5.5. Métodos de unión y división_**

_**5.1. Unir una cadena de forma iterativa**_

Método: join(iterable)

Retorna: la cadena unida con el iterable (la cadena es separada por cada uno de los elementos del iterable).

>>> formato_numero_factura = ("Nº 0000-0", "-0000 (ID: ", ")") 

>>> numero = "275" 

>>> numero_factura = numero.join(formato_numero_factura) 

>>> print numero_factura 

Nº 0000-0275-0000 (ID: 275)
***
_**5.2. Partir una cadena en tres partes, utilizando un separador**_

Método: partition("separador")

Retorna: una tupla de tres elementos donde el primero es el contenido de la cadena previo al separador, el segundo, el separador mismo y el tercero, el contenido de la cadena posterior al separador.

>>> tupla = "http://www.eugeniabahit.com".partition("www.") 

>>> print tupla 

('http://', 'www.', 'eugeniabahit.com') 
 
>>> protocolo, separador, dominio = tupla 

>>>> print "Protocolo: {0}\nDominio: {1}".format(protocolo, dominio) 

Protocolo: http:// 

Dominio: eugeniabahit.com
***
_**5.3. Partir una cadena en varias partes, utilizando un separador**_

Método: split("separador")

Retorna: una lista con todos elementos encontrados al dividir la cadena por un separador.

>>> keywords = "python, guia, curso, tutorial".split(", ") 

>>> print keywords 

['python', 'guia', 'curso', 'tutorial']
***
_**5.4. Partir una cadena en en líneas**_

Método: splitlines()

Retorna: una lista donde cada elemento es una fracción de la cadena divida en líneas.

>>> texto = """Linea 1

Linea 2

Linea 3

Linea 4

""" 

>>> print texto.splitlines() 

['Linea 1', 'Linea 2', 'Linea 3', 'Linea 4'] 

>>> texto = "Linea 1\nLinea 2\nLinea 3" 

>>> print texto.splitlines() 

['Linea 1', 'Linea 2', 'Linea 3']