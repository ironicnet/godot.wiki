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

La teoría es aburrida, entonces cambiemos de tema y vamos a lo practico. Siguiendo una larga tradición en tutoriales, El primer proyecto sera un Hola mundo. Para esto, el editor sera usado.

Cuando Godot es ejecutado sin un proyecto, El Administrador de Proyectos aparece. Esto ayuda a los desarrolladores a gestionar sus proyectos.

<p align="center"><img src="images/newproject.png"></p>

Para crear un nuevo proyecto, la opción "New Project" debe ser usada. Elije y crea una ruta para el proyecto y especifica el nombre del proyecto:

<p align="center"><img src="images/newproj.png"></p>

### Editor

Once the "New Project" is created, the next step is opening it. This will open the Godot editor. Here is how the editor looks when freshly opened:

<p align="center"><img src="images/editor.png"></p>


As mentioned before, making games in Godot feels like being in a kitchen, so let's open the refrigerator and add some fresh nodes to the project. We'll begin with a Hello World! To do this, the "New Node" button must be pressed:

<p align="center"><img src="images/newnode.png"></p>


This will open the Create Node dialog, showing the long list of nodes that can be created:

<p align="center"><img src="images/createnode.png"></p>

From there, select the "Label" node first. Searching for it is probably the quickest way:

<p align="center"><img src="images/nodesearch.png"></p>
 
And finally, create the Label! A lot happens when Create is pressed:

<p align="center"><img src="images/addedlabel.png"></p>

First of all, the scene is changed to the 2D editor (because Label is a 2D Node type), and the Label appears, selected, at the top left corner of the viewport.
The node appears in the scene tree editor (box in the top right corner), and the label properties apear in the Inspector (box in the bottom right corner).

The next step, will be to change the "Text" Property of the label, let change it to "Hello, World!":

<p align="center"><img src="images/hw.png"></p>

Ok, everything's ready to run the scene! Press the PLAY SCENE Button on the top bar (or hit F6):

<p align="center"><img src="images/playscene.png"></p>

Aaaand.. Oops.

<p align="center"><img src="images/neversaved.png"></p>

Scenes need to be saved to be run, so save the scene to something like hello.scn in Scene -> Save:

<p align="center"><img src="images/savescene.png"></p>
 
And here's when something funny happens. The file dialog is a special file dialog, and only allows to save inside the project. The project root is "res://" which means "resource path. This means that files can only be saved inside the project. For the future, when doing file operations in Godot, remember that "res://" is the resource path, and no matter the platform or install location, it is the way to locate where resource files are from inside the game.

After saving the scene and pressing run scene again, the "Hello, World!" demo should finally execute:

<p align="center"><img src="images/helloworld.png"></p>

Success!!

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

