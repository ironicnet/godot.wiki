# Sistema de Archivos

### Introducción

El uso de un sistema de archivos es aun otro tópico importante en el desarrollo de un motor. Es decir, donde se almacenan los assets, como son accesados, como varios programadores editan el mismo repositorio, etc.

En versiones iniciales del motor (e iteraciones previas antes de ser llamado Godot) usaba una base de datos.
Los assets fueron alamacenados allí y asignados por un ID. Otras propuestas fueron probadas también con bases de datos locales, archivos con metadatos, etc. Al decir verdad, y después de un largo tiempo, la simplicidad resultó ser lo mejor y Godot almacena todos los assets como archivos en el sistema de archivos.


### Implementación

Godot almacena los recursos a disco. Cualquier cosa, desde un script, hasta una escena o un archivo de imagen PNG es un recurso para el motor. Si un recurso contiene propiedades que hacen referencia a otros recursos en disco, la ruta a ese recurso es incluida. si tiene sub-recursos que están empotrados, el recurso es guardado en un solo archivo junto con todo los sub-recursos empaquetados. Por ejemplo, una recurso de fuente es a menudo guardado con la textura del caracter que está empaquetado en su interior.

Los archivos de metadatos además fueron quitados y todo el diseño del motor intenta anularlos. La razón para esto es simple, la existencia de administradores de assets y VCSs son mucho mejor que cualquier implementación que podamos hacer, así, Godot intenta lo mejor para interactuar con SVN, Git, Mercurial, Preforce, etc.

### engine.cfg

La mera existencia de este archivo marca que hay un Proyecto Godot en ese directorio y todos los sub-directorios. Este archivo contiene la configuracion del proyecto en texto claro, al estilo de win.ini, Sin embargo trabajará para marcar la existencia de un proyecto aún si el archivo esta vacío.

Ejemplo de un sistema de archivos:

```
/engine.cfg
/enemy/enemy.scn
/enemy/enemy.gd
/enemy/enemysprite.png
/player/player.gd

```

### Separador de directorios

Godot soporta solo "/" como el separador de directorio. Esto es así por razones de portabilidad. Todos los sistemas operativos lo soportan, excepto Windows, así que rutas como c:\project\engine.cfg necesitan ser escritas como c:/project/engine.cfg.


### Ruta de Recursos

Acceder a los recursos usando la capa del sistema de archivos del sistema operativo anfitrión  puede ser incomodo y no portable, Para resolver este problema, la ruta especial `"res://"` fue creada.

La ruta `"res://"` siempre apuntará al la raíz del proyecto (donde engine.cfg está ubicado, así que de echo `"res://engine.cfg"` siempre es válido).

El sistema de archivo es de lectura y escritura solo cuando se corre el proyecto localmente desde el editor. Cuando se exportó o cuando corre en un dispositivo diferente (como un teléfono o consola, o corre desde un DVD), el sistema de archivo pasa a ser solo lectura y la escritura no es permitida.


### Ruta de Usuario

Escirbir a disco es aun necesario con frecuencia, desde hacer un registro de guardado del juego hasta paquetes de contenido descargable. Para esto, el motor se asegura que hay una ruta especial `"user://"` que es siempre escribible.


### Sistema de archivo anfitrión

Por supuesto, abrir el sistema de archivos anfitrión siempre funciona, como esto es siempre útil cuando Godot es usado para escribir herramientas, pero para los proyectos lanzados esto se descontinuó y puede incluso no ser soportado en algunas plataformas.

### Inconvenientes

No todo es rosa, Usar recursos y archivos y el sistema de archivos en plano tiene dos principales desventajas, La primera es que mover lo assets por allí (renombrarlos o moverlos desde un directorio a otro dentro del proyecto) una ves ellos son referenciados eso no es fácil. Si esto está hecho, entonces las dependencias necesitarán ser re-satifechas al cargarlas.

Lo segundo es que bajo Windows u OSX, el acceso a los archivos es insensible a mayúsculas. Si un desarrollador trabaja in este sistema operativo y guarda un archivo como "myfile.PNG", entonces la referencia es a "myfile.png", esto podrá funcionar allí, pero no en cualquier otra plataforma, como un Linux, Android, etc. podría también no funcionar en binarios exportados, como usar un paquete comprimido para archivos.

Porque de esto, por favor instruye a tu equipo para usar una convención específica de nombrado para los archivos cuando trabajes con Godot!
