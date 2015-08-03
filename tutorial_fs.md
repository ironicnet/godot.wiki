# Sistema de archivos

### Introducción

El uso de un sistema de archivos también es otro asunto importante en el desarrollo de un motor. Es decir: dónde se almacenan los assets, cómo se accede a ellos, cómo hacer que varios programadores editen el mismo repositorio, etc.

En versiones iniciales del motor (y en iteraciones previas antes de llamarse Godot) usaba una base de datos. Los assets se almacenaban en ella y se les asignaba un ID. También se probaron opciones, como bases de datos locales, archivos con metadatos, etc. A decir verdad, y después de mucho tiempo, lo simple resultó ser lo mejor y Godot almacena todos los assets como archivos en el sistema de archivos.


### Implementación

Godot almacena los recursos en el disco. Cualquier cosa, desde un script, hasta una escena o un archivo de imagen PNG es un recurso para el motor. Si un recurso contiene propiedades que hacen referencia a otros recursos en el disco, se incluye la ruta a ese recurso. Si tiene sub-recursos que están empotrados, el recurso se guarda en un solo archivo junto con todo los sub-recursos empaquetados. Por ejemplo, un recurso de tipografía se guarda a menudo con la textura del carácter que está empaquetado en su interior.

Además, se quitaron los archivos de metadatos y todo el diseño del motor intenta anularlos. La razón para esto es simple: la existencia de administradores de assets y los VCSs son mucho mejores que cualquier implementación que podamos hacer, así que Godot intenta interactuar lo mejor posible con SVN, Git, Mercurial, Preforce, etc.

### engine.cfg

La mera existencia de este archivo marca que hay un Proyecto de Godot en ese directorio y todos sus sub-directorios. Este archivo contiene la configuración del proyecto en texto plano, al estilo de win.ini. Sin embargo, también funciona para marcar la existencia de un proyecto aún si el archivo esta vacío.

Ejemplo de un sistema de archivos:

```
/engine.cfg
/enemy/enemy.scn
/enemy/enemy.gd
/enemy/enemysprite.png
/player/player.gd

```

### Separador de directorios

Godot soporta solo "/" como separador de directorios. Esto es así por razones de portabilidad. Todos los sistemas operativos lo soportan, excepto Windows, así que rutas como c:\project\engine.cfg deben escribirse como c:/project/engine.cfg.


### Ruta de recursos

Acceder a los recursos usando la capa del sistema de archivos del sistema operativo anfitrión puede ser incómodo y no portable. Para resolver este problema, se creó la ruta especial `"res://"`.

La ruta `"res://"` siempre apuntará a la raíz del proyecto (donde está ubicado engine.cfg, así que, de hecho `"res://engine.cfg"` siempre es válido).

El sistema de archivos es de lectura y escritura solo cuando se ejecuta el proyecto localmente desde el editor. Cuando se exporta o cuando se ejecuta en un dispositivo diferente (como un teléfono o consola, o desde un DVD), el sistema de archivos pasa a ser de solo lectura y no se permite la escritura.


### Ruta de usuario

Escribir a disco sigue siendo necesario con frecuencia: desde guardar el estado de la partida del juego hasta paquetes de contenido descargable. Para esto, el motor se asegura que hay una ruta especial `"user://"` que es siempre escribible.


### Sistema de archivos anfitrión

Por supuesto, abrir el sistema de archivos anfitrión siempre funciona. Esto es útil cuando se usa Godot para escribir herramientas, pero para los proyectos lanzados dejó de usarse y puede incluso no ser soportado en algunas plataformas.

### Inconvenientes

No todo es color de rosa. Usar recursos y archivos y el sistema de archivos en plano tiene dos principales desventajas. La primera es que mover lo assets por allí (renombrarlos o moverlos desde un directorio a otro dentro del proyecto) una vez referenciados, no es fácil. Si se hace, se necesitará volver a construir las dependencias al cargarlas.

Lo segundo es que bajo Windows u OSX, el acceso a los archivos no es sensible a mayúsculas. Si un desarrollador trabaja en este sistema operativo y guarda un archivo como "myfile.PNG", entonces la referencia es a "myfile.png", esto podrá funcionar allí, pero no en cualquier otra plataforma, como un Linux, Android, etc. Puede que tampoco funcione en binarios exportados, como en un paquete comprimido para archivos.

Por todo ello, por favor, instruye a tu equipo para que use un convenio específico de nombrado de archivos cuando trabajen con Godot.
