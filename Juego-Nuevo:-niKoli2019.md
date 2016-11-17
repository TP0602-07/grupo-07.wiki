# Juego Nuevo: niKoli2019

Este juego fue pensado para la ultima entrega, utilizando reglas ya conocidas.

![](images/new-game.jpg)

## Reglas
1. Las regiones deben sumar la cantidad especificada (tener en cuenta que las celdas pueden pertenecer a más de una región)
2. Si deja celdas contiguas con valor 1, estas deben pertenecer a la misma región.

## Diseño


El niKoli2019 se realizó en base a las reglas creadas en los juegos correspondientes a la primera y segunda entrega del trabajo práctico. Las reglas que se eligieron son sumRule y NonContiguousEmptyInterRegionRule.

La regla sumRule se encarga de chequear que la suma total de todas las celdas de una región sumen la cantidad especificada en el juego.
La regla NonContiguousEmptyInterRegionRule es la encargada de verificar que si existen dos celdas contiguas con valor 1, estas no pertenezcan a regiones distintas.

Para la creación el juego, aprovechando que la implementación del motor de juegos fue realizado de manera genérica, se realizaron los pasos correspondientes detallados en la sección Crear un nuevo Juego.


## ¿Cómo jugar niKoli2019?


Se debe especificar posición donde insertar, y valor a insertar, con el siguiente protocolo:


posx posy valor
