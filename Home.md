# 75.10 Técnicas de Diseño - Trabajo Practico Grupal - Grupo 07

Proyecto de Trabajo Practico grupal de Técnicas de Diseño del grupo 07.

+ [[Tecnologias|https://github.com/TP0602-07/grupo-07/wiki/_new#tecnologias]]
+ [[Instalacion del proyecto|https://github.com/TP0602-07/grupo-07/wiki/_new#instalacion-del-proyecto]]
+ [[Git workflow|https://github.com/TP0602-07/grupo-07/wiki/_new#git-workflow]]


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

El segundo paso es hacer un build del proyecto, para esto en una terminal se debe ubicarse en la carpeta root del proyecto y ejecutar

`gradlew clean build`


## Git workflow

Para el desarrollo del proyecto seguiremos el modelo de Git Flow.

Los principales branches seran:
* master: branch principal. En el mismo se encontrara el codigo de la ultima entrega realizada.
* develop: branch principal de desarrollo. Aqui se encontrara el codigo actualizado para las proximas entregas. De aqui se abriran nuevos branches por feature.

Los branches de soporte seran:
* features branches: exclusivo para realizar el desarrollo de un feature. Cuando el feature se haya finalizado se mergeara al branch develop.
* release branches: branches particulares de cada release/entrega.

Para mayor detalle del mismo se puede consultar http://nvie.com/posts/a-successful-git-branching-model/
