## 1. Limpieza de campos "Country" y "City"

La limpieza de los campos se realizó con la ayuda de un Add-in de Microsoft llamado [Fuzzy Lookup](https://www.microsoft.com/en-us/download/confirmation.aspx?id=15011). 

Este Add-in se instala (al descargar el archivo solo se deben seguir las instrucciones) y queda como una pestaña adicional en Excel que se ve así:

![](https://github.com/arcangelgiraldo/askamanager/blob/main/1.png)

Al seleccionar la opción nos desplegará el siguiente menú:

![](https://github.com/arcangelgiraldo/askamanager/blob/main/2.png)

Esta aplicación requiere dos tablas: una “desordenada” (left) y una ordenada (right). En nuestro caso la desordenada es una tabla que tiene las columnas de Country y City de la base de datos original. Para la tabla ordenada, necesitamos una referencia de cómo se deberían escribir los países y ciudades, y para ello obtendremos como referencia una base de datos de ciudades del mundo de una fuente externa, como la que encontré en Simplemaps y que se puede descargar en el siguiente [Link.](https://simplemaps.com/data/world-cities)

El archivo descargado se ve así:

![](https://github.com/arcangelgiraldo/askamanager/blob/main/3.png)

Debido a que solo nos interesa el campo de country y city, copiaré solo esas columnas para la aplicación de fuzzy lookup en un archivo de Excel que contiene dos tablas (Nota: las columnas deben ser convertidas a formato tabla): 

* una tabla con las dos columnas de Country y City de la base de datos original.
* una tabla con las dos columnas de country y city obtenidas de la base de datos externa.

Ahora, para explicar el funcionamiento de la aplicación, y debido a que se requieren ajustes en parámetros de Fuzzy Lookup (como el threshold), se describe el procedimiento como una serie de iteraciones y sus resultados:

### Iteración 1

Limpieza de espacios manual, y selección de variaciones de USA y UK (debido a que, al menos con un recorrido visual, son las que más variaciones tienen y que pueden generar distorsiones en la aplicación)

Se hace en Excel lo siguiente:
* Función espacios de excel: remover espacios adicional al inicio y al final del texto
* Función minúscula: convertir el texto a minúsculas
* Se obtiene una columna con los valores únicos de los países, y visualmente se eligen los que están asociados con Unites States y United Kingdom:



## 2. Creación de campos adicionales