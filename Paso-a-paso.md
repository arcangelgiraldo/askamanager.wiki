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

![](https://github.com/arcangelgiraldo/askamanager/blob/main/4.PNG)

Con las anteriores tablas, se reemplazan (con un buscarv) estos valores, y las dos columnas se ven como se presenta a continuación

![](https://github.com/arcangelgiraldo/askamanager/blob/main/5.png)

### Iteración 2

Usar columnas Country y City para buscar su coincidencia con el threshold predeterminado de la aplicación:

En la imagen abajo se presenta de izquierda a derecha: 

* la tabla con las dos columnas originales de la base de datos (27662 registros), 
* la tabla con los países y ciudades “limpios” de una base de datos externa, 
* y al final se encuentra el resultado de fuzzy lookup. (columnas originales, columnas de la segunda tabla que coincidió, y un índice de similitud arrojado por la aplicación). 

![](https://github.com/arcangelgiraldo/askamanager/blob/main/6.png)

Del resultado mostrado, se evidencia que muchos de los registros sí tienen una coincidencia con su respectivo país y ciudad “limpios”, pero también se encuentra un problema: cuando hay dos ciudades que se llaman igual a veces toma la primera coincidencia. Este es el caso de un Cambridge (Canada) y Saint-Paul (Canada) y cuyos registros originales deberían ser United Kingdom y Unisted States respectivamente. Debido a lo anterior, en una próxima iteración se deberá ajustar el threshold de la aplicación.

### Iteración 3

Cambio de threshold. 

Al aumentar un poco el threshold, que está relacionado con el grado de similitud de las palabras para devolver la coincidencia, se encuentra que algunos de los problemas que se presentaron en la anterior iteración desaparecieron:

![](https://github.com/arcangelgiraldo/askamanager/blob/main/7.png)

Pese a la anterior mejora, se siguen evidenciando algunos problemas Por ejemplo, es el caso de un registro de Canada en la que pusieron ciudad “remote”, asumo que haciendo referencia a trabajo remoto. Esta vez el algoritmo devolvió una ciudad en Mexico. Debido a esto, decido hacer otro paso manual: los que tienen una coincidencia exacta en el país en la base de datos “limpia” que se obtuvo de una fuente externa, le voy a dar preferencia al país en ese caso. Como se muestra a continuación, luego de tener una columna de Country clean sin repetidos, hice un buscarv condicional que devuelve las coincidencias exactas, y las que no, devuelve la que arrojó la aplicación de fuzzy lookup. 

![](https://github.com/arcangelgiraldo/askamanager/blob/main/8.png)

* **Nota Final y disclaimer:** 
Para obtener mejores resultados, se hicieron más corridas modificando las opciones de la aplicación (imagen abajo). Con esto, algunos errores se fueron corrigiendo pero la ganancia marginal no era suficiente como para ameritar más corridas (sumado al hecho que cada una toma bastante tiempo, debido a que se hace en Excel de forma iterativa). Debido a lo anterior, estos campos no están 100% limpios, por lo que se debe tener cautela al interpretar la información obtenida de la base de datos y que involucre estos campos.

![](https://github.com/arcangelgiraldo/askamanager/blob/main/9.png)

Finalmente, dado que se trabajó con la misma estructura que se traía de la tabla original en el archivo “Ask A Manager Salary Survey 2021 (Responses)”, simplemente se adicionan las columnas con un nombre nuevo. Esto debido a que no se van a presentar problemas de coincidencia entre diferentes filas (vienen con el mismo orden). Adicionalmente, también copiaré la columna que arroja la aplicación llamada “Similarity” que permitirá filtrar registros “extraños” en el archivo original.

Las columnas en la base de datos modificada se ven así:

![](https://github.com/arcangelgiraldo/askamanager/blob/main/10.png)

## 2. Creación de campos adicionales

Para la base de datos modificada, se crearán los siguientes campos:
* Salario anual en pesos colombianos
* Compensaciones en pesos colombianos
* Salario total anual pesos colombianos

Para obtener los dos primeros campos se deben buscar las tasas de cambio especificadas en los campos "currency" y "currency - other". Para ello consultaremos la página: https://www.xe.com/currencyconverter/

Nota: las TRM usadas corresponden al 12/02/2022

Los pasos a realizar son:
- Se obtienen los valores únicos de las columnas Currency y Currency – other para hacer una tabla que podamos unir para hacer la conversión a pesos colombianos. 
- Con la siguiente fórmula se trae la tasa de cambio correspondiente a pesos y se multiplica por el salario y las compensaciones:

![](https://github.com/arcangelgiraldo/askamanager/blob/main/11.png)

**Notas**: 
* Se cambian manualmente unos registros que aparecían con dos monedas diferentes a las que se presentaban en los campos y que generaban cifras muy por fuera del rango normal en pesos colombianos. Estas monedas la reportaban quienes respondían en el campo "Additional context on income"

* Se encuentra que hay 108 registros con datos por debajo de 5.000 USD al año. Algunos de ellos parecen estar en escala (escribieron 50 en lugar de 50.000) y para otros registros es posible que estén reportando el salario mensual. Por ahora no se toman acciones frente a estos registros, pero se debe tener cautela con los análisis agregados que incluyan estos datos. 
