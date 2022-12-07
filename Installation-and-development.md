# Herramientas necesarias

Para poder empezar a desarrollar primero deberas instalar las herramientas necesarias. Las herrmientas que necesitas son las siguientes:
* Git
* STM32CubeIDE
* STM32CubeProgrammer
* Visual Studio
* Github
* Trello

## Git

Como herramienta de control de versiones usamos git. Esta herramienta es ampliamnete usada y problemente ya conozcas como funciona. Si no es el caso se recomienda aprender el funcionamiento básico a traves de algun tutorial.

Git se puede descargar a través del siguiente [enlace](https://git-scm.com/downloads).

## STM32CubeIDE

Como IDE de desarrollo principal del código a más bajo nivel como por ejemplo la HALAL usamos STM32CubeIDE que es el IDE oficial que proporciona ST para facilitar la programación de sus microcontroladoes. 

Usamos la siguiente versión:
```
Version: 1.10.1
Build: 12716_20220707_0928 (UTC)
```
Es importante tener la misma versión para evitar problemas de compatibilidad. Si se actualizase a una versión posterior se avisaria a todos los desarrolladores.

Podemos descargar esta herramienta desde el siguiente [enlace](https://www.st.com/en/development-tools/stm32cubeide.html). Una vez en estemos en la página elegiremos la version indicada. La página pedira que introducas tu correo electronico y te mandara el enlace de descarga a este.

## STM32CubeProgrammer

STM32CubeProgrammer es una herramienta muy útil que nos permite programar los micros sin tener que usar el STM32CubeIDE y nos permite observar y manipular la memoria del microcontrolador.

Se puede descargar desde el siguiente [enlace](https://www.st.com/en/development-tools/stm32cubeprog.html). Los pasos a seguir son los mismos que en la herrmienta anterior.

## Visual Studio

Visual Studio es el IDE que utilizamos para el desarrollo del código de más alto nivel de la libreria. Esta herramienta es ampliamente conocida y relativamente fácil de usar.

Se puede descargar del siguiente [enlace](https://visualstudio.microsoft.com/es/downloads/). Si eres estudiante de la UPV puedes utilizar la cuenta microsoft que proporciona la universidad para obtener la versión profesional, aunque la gratuita es mas que suficiente.

## Github

Como repositorio online para git utilizamos github. 
Si estas leyendo esto no necesitas más información ;).

## Trello

Trello es una herrmienta online, aunque se puede descargar como aplicación, que nos permite mantener el siguimiento de las tareas que se estan realizando.

Se puede acceder a traves del siguiente [enlace](https://trello.com/). Una vez dentro tan solo deberas registrate y solicitar acceso al trello de equipo.

# Github flow

Antes de empezar a desarrollar es importante que conozcas cual es nuestra metodologia a la hora de usar git y github.
Hay tres aspectos imporantes en el uso de nuestro repositorio. La primera y más importante es nuestra organizacion de las ramas y funcionamiento de los pull request, otros aspectos importantes son las issues y la wiki del repo. A continuación se explicaran estos tres aspectos.

## Ramas y pull requests
 Seguimos un gitflow relativamente standard. La rama `main` representa el release estable actual, de esta rama parte la rama `development` que representa la versión de desarrollo estable actual, a su vez de esta parten dos ramas más (alemenos por ahora) que son `HALAL` y `STLIB_LOW`. Estas dos ramas reprensentan el estado actual de desarrollo. 

Estas son las ramas principales del repositorio. Estas ramas se encuentran protegidas y solo se les puede hacer merge a traves de pull request y estas deben ser aceptadas por almenos dos desarrolladores distintos al que ha desarrollado el código a mergear. De esta forma nos aseguramos que el código que se va a subir es código de cálidad.

Todas las nuevas caracteristicas nuevas que se quieran implementar deben partir o bien de la rama `HALAL` o de la rama `STLIB_LOW`. Las ramas deben reprensentar caracteristicas concretas y de tamaño pequeño o mediano. Si una tarea es compleja y requiere mucho código se debe repartir en varias ramas. Estas ramas deben seguir la siguiente convencion de nombre: `features/<feture-name>` por ejemplo `features/Flash`.

```mermaid 
gitGraph
        checkout main
        commit id: "1 Initial commit"
        commit id: "2 New branch"
        branch development
        commit id: "3 New branch"

        branch HALAL
        commit id: "4 New branch"

        checkout HALAL
        branch features/Flash
        checkout features/Flash
        commit id: "6 Read flash finished"
        commit id: "8 Write and tests"

        checkout HALAL
        merge features/Flash
        checkout development
        merge HALAL
        checkout main
        merge development
```
Una vez terminemos de desarrollar la caracteristica en la rama correspondiente debemos hacer un pull request para poder subir este código a la rama principal correspondiente, por ejemplo si estubieses haciendo el servicio de la memoria flash como en el ejemplo anterior harias pull request de `features/Flash -> HALAL`.

Los pull request deben seguir una estructura estandard para facilitar la interpretación de estos. Pueden contener los siguientes puntos:

1. Explicación de la caracteristica
2. Ejemplos de uso
3. Tests que se han pasado
4. Notas y/o advertencias

Como minimo un pull request debe contener el punto 1 y 3. Dependiendo de la complejidad de la caracteristica será muy recomendable añadir ejemplos de uso. Como ejemplo de pull request minimo (explicacion y tests) se puede ver en el siguiente [enlace](https://github.com/HyperloopUPV-H8/ST-LIB/pull/65) (el apartado documentacion y error handler en este caso contarian como parte de la explicación aunque no es necesario añadirlo).

Existen dos tipos de pull request, los normales y los draft pull request. Los primeros en cuanto son publicados pasan a la espera de ser revisados y aprobados. Los segundos son interesantes porque sirven para cuando la rama aun esta en desarrollo o le faltan por pasar los tests pero quieres que otros desarrolladores las puedan ir revisando para recivir feedback sin que puede ser aceptada hasta que lo indiques. El tipo de pull request se puede elegir dandole a la flecha al lado de la opcion de crear el pull request.

![image](https://user-images.githubusercontent.com/58437819/206160037-1053e1af-7f6e-4552-ad5c-ea7704285bfe.png)

Antes de crear el pull request es tambien **importante** añadir como reviewers y assignees a todos los desarrolladores para que el bot de Slack los notifique. También debes añadir las labels y la milestones correspondientes.

Una vez tu pull request haya sido aceptado ya podras hacer merge. Finalmente si no se trataba de una caracteristica muy importante es recomendable borrar la rama.

### Notas y comandos

| :warning: WARNING          |
|:---------------------------|
|❗ Do not upload your local config files ❗ |

A la hora de subir tu codigo al repositorio es importante que tengas en cuenta algunas cosas. La primera y más importante es que debes evitar subir los archivos locales de configuración del proyecto. Es decir no debes subir el contenido de `.cproject` entre otros.

Before you start developing, use this commands to tell git that you don't want to update the standard configuration files:

```git
git update-index --skip-worktree .\.cproject
git update-index --skip-worktree .\.settings\
git update-index --skip-worktree .\.settings\language.settings.xml
```
It may also be necesary to ignore other files, in this case it is as simple as using the same command but specifying the path to the folder or file that you want to ignore.

If you want to undo this, just do:
```git
git update-index --no-skip-worktree .\.cproject
git update-index --no-skip-worktree .\.settings\
git update-index --no-skip-worktree .\.settings\language.settings.xml
```

Si estas usando linux recuerda cambiar las `\` por `/`.

## Issues

Las issues son un aspecto importante en el desarrollo, estas nos permiten mantener un seguimiento de los problemas que se van encontrando en la libreria. Cualquiera que este usando nuestra libreria puede abrir un issue para notificar tanto de un problema como de una caracteristca que no esta y nos gustaria que estubiera.

Las issues no tienen una estructura definida pero deben tener un titulo corto pero descriptivo y en el cuerpo de la issue debe estar explicada lo mas detalladamente posible.

Tambien es importante asignar a los desarrolladores y añadir las etiquetas correspondientes. Un ejemplo de issue se puede ver en el siguiente [enlace](https://github.com/HyperloopUPV-H8/ST-LIB/issues/62)

## WIKI

La wiki esta cada vez teniendo más importancia pues sirve como guia de uso y para documentar la libreria. Uno de los objetivos de H8 es documentar todo el trabajo para poder transmir todo el conocimiento adquirido y esta opción de github nos aporta la posibilidad de realizarlo de una forma estructurada. Esto permite que el acceso a la información sea cómodo, fácil y rápido.

Por ello deberas aprender a usar esta herramienta que nos fácilita github. La wiki esta formada a base de páginas. Incluso el footer y la barra lateral son páginas, y como toda pagina se pueden modificar.

Las páginas se escribe y estructuran usando `markdown` que es un lenguage sencillo que te permite dar formato a texto usando texto plano. Conocer los aspectos básicos de `markdown` es clave para poder escribir paginas para la wiki, por ello se recomienda seguir la guia oficial de github (o cualquier otra) a la que se puede acceder a traves del siguiente [enlace](https://docs.github.com/es/get-started/writing-on-github/getting-started-with-writing-and-formatting-on-github) para poder escribir lo mejor posible las páginas de la wiki.

A parte de dar formato al texto `markdown` tambien permite crear gráficos como el diagrama de las ramas de git que habreis visto más arriba o añadir código con hightlight de la sintaxis entre muchas otras cosas.


