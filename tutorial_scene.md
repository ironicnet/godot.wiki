# Escenas y Nodos

### Introducción

<p align="center"><img src="images/chef.png"></p>

Imagina por un segundo que tu no eres más un desarrollador de juegos, sino, un chef!, así que cambia tu estilo hipster y cámbiala por un toque y una chaqueta doblemente abotonada. Ahora, en vez de hacer juegos, tu creas unas nuevas y deliciosas recetas para tus invitados.

Entonces, Como hace un chef para crear una receta?. Las recetas están divididas en 2 partes, la primera son los ingredientes y la segunda las instrucciones para prepararla. De esta forma, cualquiera puede seguir la receta y saborear su magnifica creación.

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

In Godot, la habilidad para ordenar nodos en esta forma permite una poderosa herramienta para organizar los proyectos. Dado que los diferentes nodos tienen diferentes funciones, combinarlos permite crear funciones más complejas.

Esto probablemente no es claro aun y no tiene mucho sentido, pero todo hará clic unas cuantas secciones más adelante. El echo más importante para recordar por ahora es que los nodos existen y pueden ser ordenados de esta forma.

### Escenas

<p align="center"><img src="images/scene.png"></p>

Ahora que la existencia de nodos ha sido definida, el próximo paso lógico es explicar que es una Escena.
Una escena está compuesta de un grupo de nodos organizados jerárquicamente (en estilo de árbol). Esta tiene las siguientes propiedades:
*  Una escena siempre tiene un solo nodo raíz
*  Las Escenas pueden ser guardadas en disco y cargadas de vuelta.
*  Las Escenas pueden ser *instanciadas* (más sobre eso después).
*  Ejecutar un juego significa ejecutar una escena. 
*  Puede haber varias escenas en un proyecto, pero para iniciar, una de ellas debe ser seleccionada para ser cargada primero.

Básicamente, El editor de Godot es un *editor de escena*. Tiene un montón de herramientas para editar escenas 2D y 3D, así como, una interfaz de usuario, pero todo el editor gira en torno al concepto de la edición de una escena y los nodos que la componen. 

### Creando un Nuevo Proyecto

La teoría es aburrida, entonces cambiemos de tema y vamos a lo práctico. Siguiendo una larga tradición en tutoriales, El primer proyecto será un Hola mundo. Para esto el editor será usado.

Cuando Godot es ejecutado sin un proyecto, El Administrador de Proyectos aparece. Esto ayuda a los desarrolladores a gestionar sus proyectos.

<p align="center"><img src="images/newproject.png"></p>

Para crear un nuevo proyecto, la opción "New Project" debe ser usada. Elije y crea una ruta para el proyecto y especifica el nombre del proyecto:

<p align="center"><img src="images/newproj.png"></p>

### Editor

Luego que el "Nuevo Proyecto" es creado, el siguiente paso es abrirlo. Este abrirá el editor de Godot. Así es como el editor se ve cuando recién es abierto:

<p align="center"><img src="images/editor.png"></p>

Como mencioné antes, hacer juegos en Godot es como empezar en una cocina, vamos a abrir el refrigerador y agragar algunos nodos frescos al proyecto. Comenzaremos con un Hola Mundo!. Para hacer esto, El boton "New Node" debe ser presionado:

<p align="center"><img src="images/newnode.png"></p>

Este abrirá el dialogo de Creador de Nodo, mostrando una larga lista de nodos que pueden ser creados:

<p align="center"><img src="images/createnode.png"></p>

Desde allí, selecciona el nodo "Label" primero. Buscar por él es probablemente la forma más rápida:

<p align="center"><img src="images/nodesearch.png"></p>

Y finalmente, crea el Label! Un montón de cosas pasan cuando Crear es presionado:

<p align="center"><img src="images/addedlabel.png"></p>

Primero que todo, la escena es cambiada al editor 2D (porque Label es un tipo de nodo 2D), y el Label aparece seleccionado, en la esquina superior izquierda del Viewport.

El nodo aparece en el editor de árbol de la escena (caja en la esquina superior derecha), y el las propiedades de Label aparecen en el Inspector (caja en la esquina inferior derecha)

El siguiente paso, sera cambiar la propiedad "Text" del Label, cambialo a "Hello, World!":

<p align="center"><img src="images/hw.png"></p>

Bien, todo esta listo para ejecutar la escena!, Presiona el botón PLAY SCENE en la barra superior (o presiona F6)

<p align="center"><img src="images/playscene.png"></p>

Yyyyy.. Oops.

<p align="center"><img src="images/neversaved.png"></p>

Las Escenas necesitan ser guardadas para ser ejecutadas, entonces guarda la escena con algo como hello.scn en Scene -> Save:

<p align="center"><img src="images/savescene.png"></p>
 
Y aqui es cuando algo divertido pasa. El dialogo de archivo es un dialogo de archivo especial, y solo permite guardar dentro del proyecto. La raíz del proyecto es "res://" que significa "ruta de recursos". Esto quiere decir que los archivos pueden ser solo guardados dentro del proyecto. Para el futuro, cuando hagas operaciones con archivos en Godot, recuerda que "res://" es la ruta de recursos, y no importa la plataforma o la ubicación de instalación, esta es la forma de ubicar donde están los archivos de recursos dentro del juego 

Después guarda la escena y presiona ejecutar escena de nuevo, El demo "Hello, World!" debería finalmente ejecutarse:

<p align="center"><img src="images/helloworld.png"></p>

Listo!!

### Configuring the Project

Ok, It's time to do some configuration to the project. Right now, the only way to run something is to execute the current scene. Projects, however, have several scenes so one of them must be set as the main scene. This scene is the one that will be loaded at the time the project is run. 

These settings are all stored in the engine.cfg file, which is a plaintext file in win.ini format, for easy editing. There are dozens of settings that can be set in that file to alter how a project executes, so to make matters simpler, a project setting dialog exists, which is sort of a frontend to editing engine.cfg

To access that dialog, simply go to Scene -> Project Settings.

Once the window opens, the task will be to select a main scene. This can be done easily by changing the application/main_scene property and selecting 'hello.scn'.

<p align="center"><img src="images/main_scene.png"></p>

With this change, pressing the regular Play button (or F5) will run the project, no matter which scene is being edited.

Going back to the project settings dialog. This dialog provides a lot of options that can be added to engine.cfg and show their default values. If the default value is ok, then there isn't any need to change it.
When a value is changed, a tick is marked to the left of the name. This means that the property will be saved to the engine.cfg file and remembered. 

As a side note, for future reference and a little out of context (this is the first tutorial after all!), it is also possible to add custom configuration options and read them in run-time using the [Globals](class_globals) singleton. 

### To Be Continued...

This tutorial talks about "Scene**s** and Node**s**", but so far there has been only **one** scene and **one** node! Don't worry, the next tutorial will deal with that...

