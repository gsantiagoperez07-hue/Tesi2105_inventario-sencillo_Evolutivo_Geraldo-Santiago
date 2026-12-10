# Inventario Sencillo Evolutivo - v4.0

## Problema que atiende
Este programa permite registrar un producto, su cantidad disponible y su precio.Calcula el valor total del inventario utilizando la cantidad y el precio del producto.

## Usuario principal
Esta dirigido a una persona que necesita llvar un control basico de productos e inventario.

## Descripcion
El programa solicita al usuario el nombre dee un producto, la cantidad disponible y su precio.
Luego realiza un calculo para obtener el valor total del inventario. Finalmente, muestra la informacion del producto y el resultado del calculo de forma clara.

## Funcionamiento del proyecto final

Clase Producto: Guarda el nombre, la cantidad y el precio.
Calculo del inventario: Multiplica la cantidad por el precio.
Validaciones: Evita cantidades y precios negativos, y detecta entradas numericas incorrectas.
Estado del producto: Indica si esta agotado, quedan pocas  unidades o hay inventario disponible.
Ciclo while: Permite registrar varios productos.
Finnalizarcion: El usuario puede escribir "no" para terminar el programa.

## Pruebas realizadas

Se probaron productos disponibles, agotados, cantidades bajas, numeros negativos y entradas incorrectas.

El programa repondio correctamente en las pruebas realizadas.

## Autor
Geraldo Santiago Perez

## Requisitos 

Tener Python 3 instalado en la computadora.
No necesita bibliotecas externas.

## Instrucciones de uso 

1. Descargar el archivo programa_personal.py.
2. Abrir una terminal en la carpeta del archivo.
3. Ejecutar: python programa_personal.py
4. Escribir el nombre, cantidad y precio del producto.
5. Revisar el resultado del inventario.
6. Escribir "no" para finalizar.

## Ejemplo de uso

Producto: Lapiz
Cantidad: 10 
Precio: 2.50
Valor total del inventario: $25.00
Estado: Inventario disponible.

## Version

Proyecto final - Inventario Sencillo Evolutivo.

Version final: 4.0

## Conceptos de Programacion Orientada a objetos

Archivo principal:
programa_persoanl.py

Clase Producto: almacen el nombre, la cantidad y el precio.

Metodo __init__(): inicializa los atributos del producto.

Metodo calcular_valor(): calcular el valor total del inventario.

Objeto nuevo_producto: representa el producto registrado.

Encapsulacion: los datos y el calculo del producto estan organizados dentro de la clase Producto.


## Historial de versiones
- v1.0:Registro de productos y calculo de su valor.
- v2.0:Incorporacion de condiciones y ciclos.
- v3.0:Organizacion del codigo mediante funciones.
- v4.0:Incorporacion de clases, objetos, validaciones y manejo de excepciones.

## Resultado de pruebas 
| Pruebas|Resultado|
|---|---|
|10 x 2.50|$25.00|
|Cantidad 0|Agotado|
|Cantidad 3|Pocas unidades|
|Cantidad negativa|Error|

## Comando alternativo de ejecucion
En Windows tambien se puede ejecutar el programa utilizando:

py programa_personal.py

## Limitaciones actuales
El programa no almacena permanentemente los productos. En futuras versiones se propone incorporar almacenamiento de datos y un menu para administra el inventario.

## Informacion academica
Autor: Geraldo Santiago Perez.
Curso: TESI 2105.
Instituto Tecnologico de Puerto Rico, Recinto de San Juan.
Proyecto final: diciembre de 2026.
