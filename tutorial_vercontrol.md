# Control de Versión & Organización de Proyecto

## Introducción

Este tutorial apunta a proponer un flujo de trabajo simple sobre como organizar tus proyectos. Debido a que Godot permite al programador usar el file-system como el o ella quiera, encontrar una forma de organizar los proyectos cuando se empieza a usar el engine puede ser algo desafiante. Por este motivo, un flujo de trabajo sera descrito, el cual puede ser usado o no, pero debería funcionar como un punto de partida.

Adicionalmente, usar control de versiones puede ser difícil por ello también lo incluimos.

## Organización

Otros motores de juegos a menudo trabajan teniendo una base de datos de assets, donde tu puedes navegar por imágenes, modelos, sonidos, etc. Godot es mas scene-based (basado en escenas) por naturaleza por lo que la mayoría del tiempo los assets están integrados dentro de las escenas o solo existen como archivos pero referenciados desde escenas. 

## Importación & Carpeta del Juego

Es a menudo necesaria la importación de assets en Godot. Como el origen de los assets para importar son también reconocidos como recursos por el engine, esto puede volverse un problema si ambos están dentro de la carpeta del proyecto, porque al momento de exportar el exportador va a reconocerlos y a exportarlos también.

Para resolver esto, es una buena practica tener tu carpeta de juego dentro de otra carpeta (la carpeta del proyecto). Esto permite tener los assets separados de los assets fuente, y también permite usar control de versión (como svn o git) para ambos. Aquí hay un ejemplo:

```
myproject/art/models/house.max
myproject/art/models/sometexture.png
myproject/sound/door_open.wav
myproject/sound/door_close.wav
myproject/translations/sheet.csv
```
Luego también, el juego propiamente esta, en este caso, dentro de una carpeta game/ :
```
myproject/game/engine.cfg
myproject/game/scenes/house/house.scn
myproject/game/scenes/house/sometexture.tex
myproject/game/sound/door_open.smp
myproject/game/sound/door_close.smp
myproject/game/translations/sheet.en.xl
myproject/game/translations/sheet.es.xl
```

Siguiendo este diseño, muchas cosas pueden ser hechas:

* El proyecto entero sigue estando dentro de una carpeta (myproyect/)
* Exportando el proyecto no exportara los archivos .wav y .png que fueron importados
* myproyect/ puede ser puesto directamente dentro de un VCS (como svn o git) para control de versión, tanto los assets del juego como fuente serán seguidos.
* Si un equipo esta trabajando en el proyecto, los assets pueden ser re-importados por otros miembros del proyecto, porque Godot mantiene un seguimiento de los assets fuente usando paths relativos.

## Organización de la escena

Dentro de la carpeta del juego, una pregunta que generalmente aparece is como organizar las escenas en el filesystem. Muchos desarrolladores intentan con la organización basada en tipo de assets y terminan teniendo un desorden en poco tiempo, por lo que la mejor respuesta probablemente es organizarlos basados en como el juego funciona y no basados en el tipo de asset. Aquí algunos ejemplos:

Si estas organizando tu proyecto basado en tipo de asset, luciría así:
```
game/engine.cfg
game/scenes/scene1.scn
game/scenes/scene2.scn
game/textures/texturea.png
game/textures/another.tex
game/sounds/sound1.smp
game/sounds/sound2.wav
game/music/music1.ogg
```

Lo que en general es una mala idea. Cuando un proyecto comienza a crecer mas allá de cierto punto, esto se vuelve inmanejable. Es realmente difícil saber que pertenece donde.

Es generalmente una mejor idea usar organización basada en contexto-juego, algo como esto:
```
game/engine.cfg
game/scenes/house/house.scn
game/scenes/house/texture.tex
game/scenes/valley/canyon.scn
game/scenes/valley/rock.scn
game/scenes/valley/rock.tex
game/scenes/common/tree.scn
game/scenes/common/tree.tex
game/player/player.scn
game/player/player.gd
game/npc/theking.scn
game/npc/theking.gd
game/gui/main_screen/main_sceen.scn
game/gui/options/options.scn
```

Este modelo o modelos similares permiten a los proyectos crecer hasta tamaños realmente grandes y aun ser completamente manejables. Fijate que todo esta basado en partes del juego que pueden ser nombradas o descritas, como la pantalla de configuración o el valle. Debido a que en Godot todo esta hecho con escenas, y todo lo que puede ser nombrado o descrito puede ser una escena, este flujo de trabajo es muy prolija y de fácil trato.

## Archivos de Cache

Godot usa un archivo oculto llamado ".fscache" en la raíz del proyecto. En el, se cachean los archivos del proyecto y son usados para rápidamente saber cuando uno es modificado. Asegurate de **no subir este archivo** a git o svn, ya que contiene información local y puede confundir otra instancia del editor en otra computadora.