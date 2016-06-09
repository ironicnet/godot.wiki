# Escenas y Nodos (Editando)

### Introducción

<p align="center"><img src="images/chef.png"></p>

Imagina por un segundo que tú no eres más un desarrollador de juegos, sino ¡un chef! Así que cambia tu estilo hipster y cámbiala por un toque y una chaqueta doblemente abotonada. Ahora, en vez de hacer juegos, tú creas unas nuevas y deliciosas recetas para tus invitados.

Entonces, ¿cómo hace un chef para crear una receta?. Las recetas están divididas en 2 partes, la primera son los ingredientes y la segunda las instrucciones para prepararla. De esta forma, cualquiera puede seguir la receta y saborear tu magnifica creación.

Hacer juegos en Godot se siente más o menos de la misma manera. Usar el motor se siente como empezar en una cocina. En esta cocina, los *nodos* son como un refrigerador lleno de ingredientes frescos para cocinarlos.

Hay muchos tipos de nodos, algunos muestran imágenes, otros reproducen sonido, otros muestran modelos 3D, etc.
Hay docenas de ellos.

### Nodos

Pero vamos a lo básico. Un nodo es un elemento básico para crear juegos, y tiene las siguientes características:

*  Tiene un nombre.
*  Tiene propiedades editables.
*  Puede recibir una llamada a procesar en cada frame.
*  Puede ser extendido (tener más funciones).
*  Puede ser agregado a otros nodos como hijo.

<p align="center"><img src="images/tree.png"></p>
Lo último es muy importante. Los nodos pueden tener otros nodos como hijos. Cuando se ordena en esta forma, los nodos se convierten en un *árbol*.

En Godot, la habilidad para ordenar nodos en esta forma permite una poderosa herramienta para organizar los proyectos. Dado que los diferentes nodos tienen diferentes funciones, combinarlos permite crear funciones más complejas.

Esto probablemente no es claro aún y no tiene mucho sentido, pero todo hará clic unas cuantas secciones más adelante. El hecho más importante para recordar por ahora es que los nodos existen y pueden ser ordenados de esta forma.

### Escenas

<p align="center"><img src="images/scene.png"></p>

Ahora que la existencia de nodos ha sido definida, el próximo paso lógico es explicar qué es una Escena.
Una escena está compuesta de un grupo de nodos organizados jerárquicamente (en estilo de árbol). Esta tiene las siguientes propiedades:
*  Una escena siempre tiene un solo nodo raíz.
*  Las Escenas pueden ser guardadas en disco y cargadas de vuelta.
*  Las Escenas pueden ser *instanciadas* (más sobre esto después).
*  Ejecutar un juego significa ejecutar una escena. 
*  Puede haber varias escenas en un proyecto, pero para iniciar, una de ellas debe ser seleccionada para ser cargada primero.

Básicamente, El editor de Godot es un *editor de escena*. Tiene un montón de herramientas para editar escenas 2D y 3D, así como, una interfaz de usuario, pero todo el editor gira en torno al concepto de la edición de una escena y los nodos que la componen. 

### Creando un Nuevo Proyecto

La teoría es aburrida, entonces cambiemos de tema y vamos a lo práctico. Siguiendo una larga tradición en tutoriales, el primer proyecto será un "Hola Mundo!". Para esto el editor será usado.

Cuando Godot es ejecutado sin un proyecto, El Administrador de Proyectos aparece. Esto ayuda a los desarrolladores a gestionar sus proyectos.

<p align="center"><img src="images/newproject.png"></p>

Para crear un nuevo proyecto, la opción "New Project" debe ser usada. Elije y crea una ruta para el proyecto y especifica el nombre del proyecto:

<p align="center"><img src="images/newproj.png"></p>

### Editor

Luego que el "Nuevo Proyecto" es creado, el siguiente paso es abrirlo. Este abrirá el editor de Godot. Así es como el editor se ve cuando recién es abierto:

<p align="center"><img src="images/editor.png"></p>

Como mencioné antes, hacer juegos en Godot es como empezar en una cocina, vamos a abrir el refrigerador y agregar algunos nodos frescos al proyecto. Comenzaremos con un "Hola Mundo!". Para hacer esto, el botón "New Node" debe ser presionado:

<p align="center"><img src="images/newnode.png"></p>

Este abrirá el diálogo de Creador de Nodo, mostrando una larga lista de nodos que pueden ser creados:

<p align="center"><img src="images/createnode.png"></p>

Desde allí, selecciona el nodo "Label" primero. Buscar por él es probablemente la forma más rápida:

<p align="center"><img src="images/nodesearch.png"></p>

Y finalmente, ¡crea el Label! Un montón de cosas pasan cuando Crear es presionado:

<p align="center"><img src="images/addedlabel.png"></p>

Primero que todo, la escena es cambiada al editor 2D (porque Label es un tipo de nodo 2D), y el Label aparece seleccionado, en la esquina superior izquierda del Viewport.

El nodo aparece en el editor de árbol de la escena (caja en la esquina superior derecha), y las propiedades de Label aparecen en el Inspector (caja en la esquina inferior derecha)

El siguiente paso, será cambiar la propiedad "Text" del Label, cámbialo a "Hello, World!":

<p align="center"><img src="images/hw.png"></p>

Bien, ¡todo está listo para ejecutar la escena!, Presiona el botón PLAY SCENE en la barra superior (o presiona F6)

<p align="center"><img src="images/playscene.png"></p>

Yyyyy.. Oops.

<p align="center"><img src="images/neversaved.png"></p>

Las Escenas necesitan ser guardadas para ser ejecutadas, entonces guarda la escena como hello.scn en Scene -> Save:

<p align="center"><img src="images/savescene.png"></p>
 
Y aquí es cuando algo divertido pasa. El diálogo de archivo es un diálogo de archivo especial, y solo permite guardar dentro del proyecto. La raíz del proyecto es "res://" que significa "ruta de recursos". Esto quiere decir que los archivos solo pueden ser guardados dentro del proyecto. Para el futuro, cuando hagas operaciones con archivos en Godot, recuerda que "res://" es la ruta de recursos, y no importa la plataforma o la ubicación de instalación, esta es la forma de ubicar en dónde están los archivos de recursos dentro del juego.

Después guarda la escena y presiona ejecutar escena de nuevo, El demo "Hello, World!" debería finalmente ejecutarse:

<p align="center"><img src="images/helloworld.png"></p>

¡Listo!

### Configurando el Proyecto

Bien, es tiempo de hacer alguna configuración del proyecto. Justo ahora, la única forma de ejecutar algo es ejecutar la escena actual. Los Proyectos, sin embargo, tienen muchas escenas, entonces una de ellas debe ser elegida como la escena principal. Esta escena es la única que será cargada al momento de que el proyecto se ejecute.

Esas configuraciones son todas almacenadas en el archivo engine.cfg, el cual es un archivo de texto plano en formato ini de Windows, para ser fácilmente editado. Hay docenas de configuraciones que pueden ser cambiadas en ese archivo para modificar cómo un proyecto se ejecuta, así que para hacer las cosas más simples existe un diálogo de configuración del proyecto, que es una especie de interfaz para editar engine.cfg.

Para entrar al diálogo, simplemente ve a Scene -> Project Settings.

Luego de que la ventana se ha abierto, la tarea será seleccionar una escena principal. Esto puede hacerse fácilmente cambiando la propiedad application/main_scene y seleccionado 'hello.scn'.

<p align="center"><img src="images/main_scene.png"></p>

Con este cambio, presionando el botón simple Play (o F5) podrás ejecutar el proyecto, no importa qué escena se está editando.

Volviendo al diálogo de configuraciones del proyecto, este diálogo provee un montón de opciones que pueden ser agregadas al engine.cfg y mostrar sus valores por defecto. Si el valor por defecto está bien, entonces no es necesario cambiarlo. Cuando un valor es cambiado, una palomita es marcada a la izquierda del nombre. Esto significa que la propiedad será guardada al archivo engine.cfg y recordada.

Como nota al margen, para futuras referencias y un poco fuera de contexto (¡este es el primer tutorial después de todo!), es también posible agregar opciones de configuraciones personalizadas y leerlas en tiempo de ejecución usando el singletón [Globals](class_globals).


### Continuará...

Este tutorial habla sobre "Escenas y Nodos", pero hasta ahora solo ha habido ¡**una** escena y **un** nodo! No te preocupes, el próximo tutorial se ocupará de eso...

<br>
[<-&ensp; Atrás](https://github.com/ironicnet/godot/wiki)
&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;
[Siguiente &ensp;->](https://github.com/ironicnet/godot/wiki/tutorial_instancing)