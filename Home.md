# 75.10 Técnicas de Diseño - Trabajo Practico Grupal - Grupo 07

Proyecto de Trabajo Practico grupal de Técnicas de Diseño del grupo 07.

El proyecto trata de un motor de generación de juegos que permita prototipar juegos similares a los de la [revista Nikoli](https://en.wikipedia.org/wiki/Nikoli).


+ [[Tecnologias|https://github.com/TP0602-07/grupo-07/wiki#tecnologias]]
+ [[Instalacion del proyecto|https://github.com/TP0602-07/grupo-07/wiki#instalacion-del-proyecto]]
+ [[Ejecucion de los juegos|https://github.com/TP0602-07/grupo-07/wiki#ejecucion-de-los-juegos]]
+ [[Git workflow|https://github.com/TP0602-07/grupo-07/wiki#git-workflow]]
+ [[Patrones|https://github.com/TP0602-07/grupo-07/wiki#patrones]]


## Tecnologias

Las tecnologias usadas en el desarrollo del proyecto fueron las siguientes:

* Java 8
* Gradle
* Google GSON
* JUnit
* Mockito
* Checkstyle
* Findbugs
* PMD
* JaCoCo

## Instalacion del proyecto

En primer lugar se debe hacer un clone del repositorio del proyecto en la maquina local en la cual se desea ejecutar.

El segundo paso es hacer un build del proyecto, para esto en una terminal se debe ubicarse en la carpeta raiz del proyecto y ejecutar

`gradlew clean build`

Una vez realizado esto, se debera configurar el proyecto en el IDE IntellijIDEA. Para esto se debe hacer un import del proyecto seleccionandolo como proyecto gradle.

## Ejecucion de los juegos

Una vez completa la instalacion del juego y su configuracion en IntellijIDEA, se podra correr el juego ejecutando la clase principal NikoliMain.

Alli es donde podra elegir el juego a jugar en la terminal.

Hay que tener en cuenta que los juegos utilizan archivos JSONs para configurar el tablero y sus reglas. De la misma forma los juegos se ejecutan siguiendo jugadas detalladas en el JSON de jugadas. Por todo esto, es indispensable contar con los siguientes archivos:
+ $ROOT_PROYECTO/src/main/resources/configurationFiles/$NOMBRE_JUEGO/$NOMBRE_JUEGO-board.json
+ $ROOT_PROYECTO/src/main/resources/configurationFiles/$NOMBRE_JUEGO/$NOMBRE_JUEGO-rules.json
+ $ROOT_PROYECTO/src/main/resources/plays/$NOMBRE_JUEGO-plays.json

Si alguno de estos archivos no se encuentra la aplicacion le informara un error.

Al finalizar una ejecucion correcto, en la carpeta raiz del proyecto podra encontrar un archivo $NOMBRE_JUEGO-plays-result.json con el detalle de cada jugada ejecutada.

## Git workflow

Para el desarrollo del proyecto seguiremos el modelo de Git Flow.

Los principales branches seran:
* master: branch principal. En el mismo se encontrara el codigo de la ultima entrega realizada.
* develop: branch principal de desarrollo. Aqui se encontrara el codigo actualizado para las proximas entregas. De aqui se abriran nuevos branches por feature.

Los branches de soporte seran:
* features branches: exclusivo para realizar el desarrollo de un feature. Cuando el feature se haya finalizado se mergeara al branch develop.
* release branches: branches particulares de cada release/entrega.

Para mayor detalle del mismo se puede consultar http://nvie.com/posts/a-successful-git-branching-model/

## Ejecucion de los juegos

Una vez completa la instalacion del juego y su configuracion en IntellijIDEA, se podra correr el juego ejecutando la clase principal NikoliMain.

Alli es donde podra elegir el juego a jugar en la terminal.


# Crear un nuevo juego

Cuando encaramos el diseño del motor de juegos, lo hicimos de la manera más genérica posible para facilitar la creación de nuevos juegos con nuevas reglas y nuevas disposiciones de tablero. Por ello los pasos para la creación de un nuevo juego (con reglas ya conocidas, implementadas en los juegos que ya tiene incorporado el motor) se explican a continuación.
Hay que tener en cuenta que los juegos utilizan archivos JSONs para configurar el tablero y sus reglas. De la misma forma los juegos se ejecutan siguiendo jugadas detalladas en el JSON de jugadas. Por todo esto, es indispensable contar con los siguientes archivos:
+ $ROOT_PROYECTO/src/main/resources/configurationFiles/$NOMBRE_JUEGO/$NOMBRE_JUEGO-board.json
+ $ROOT_PROYECTO/src/main/resources/configurationFiles/$NOMBRE_JUEGO/$NOMBRE_JUEGO-rules.json
+ $ROOT_PROYECTO/src/main/resources/plays/$NOMBRE_JUEGO-plays.json

Si alguno de estos archivos no se encuentra la aplicacion le informara un error.

# Una alternativa de CountryRoad

Al desarrollar el conocido juego CountryRoad, implementamos una variante de este, agregandole una nueva regla. Esta es, que el circuito que se arma debe ser "sin levantar el lápiz". Es decir, la celda dibujada debe ser contigua horizontal o verticalmente a la anterior, y cuando se cierra el circuito, el mismo debe ser por donde fue su comienzo.
La regla que realiza esta validación fue llamada CorrectCircuitRule

## Reglas

Cada juego tiene reglas asociadas, las cuales deben cumplirse para no perder. El chequeo de estas reglas, se realizan jugada tras jugada, es decir, si el jugador se equivoca antes de terminar el juego, no se espera a ese momento para comunicarle si ganó o perdió, sino que instantáneamente después de la jugada es notificado en caso una mala jugada.
Las reglas utilizadas por cada juego fueron

 Sudoku
+ NonRepeatNumberRule

Kakuro
+ NonRepeatNumberRule
+ SumRule

IshiNoHeya
+ NotRepeatNumberRule
+ RegioMultiplicationRule

CountryRoad
+ CorrectCircuitRule
+ NonContiguousEmptyInterRegionRule
+ PassedRegionRule

niKoli2019
+ SumRule
+ NonContiguousEmptyInterRegionRule

## Patrones
Durante el desarrollo del trabajo práctico se hizo uso de diferentes patrones de diseño para resolver diferentes problemas surgidos.

En las clases encargadas de la lectura de JSONs de configuracion se utilizo el patron Template Method, resolviendo toda la logica comun a la lectura en una clase madre abstracta e implementando metodos abstractos de la misma en las clases hijas.
Se utilizo tambien el patron Factory para la creacion de los objetos relacionados a las reglas y Builder para la creacion del tablero.
Para resolver la implementacion de la funcionalidad UNDO se utilizo el patron command.


