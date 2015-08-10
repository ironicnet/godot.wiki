# Singletons (AutoLoad) (Editandooooo!!!)

### Introducción

Los singletons de escena son una cosa muy útil, ya que representan un caso de uso muy común. Sin embargo no queda inmediatamente claro donde yace su valor..

El sistema de escenas es muy útil, pero por sí mismo tiene algunos inconvenientes:

*  No existe un lugar "en común" donde almacenar información (como el núcleo, items obtenidos, etc) entre dos escenas.
*  Es posible hacer una escena que carga otras escenas como hijas y las libera, mientras guarda esa información, pero entonces no es posible correr una escena sola, esperando la misma funcione.
*  También es posible almacenar información persistente en disco (en `user://`) y hacer que las escenas siempre la carguen, pero guardar y cargar esa información mientras se cambia de escena es incómodo.

Entonces, depués de usar Godot por un tiempo, queda claro que es necesario tener partes de la escena que:

*  Siempre son cargadas, sin importar qué escena se abre desde el editor.
*  Puedan guardar variabled globales, como la información del jugador, items, dinero, etc.
*  Soporten intercambio de escenas y transiciones.
*  Simplemente tienen algo que actúa como un singleton, ya que GDScript no soporta variables globales en su diseño.

Por ello existe la opción de auto-cargado (autoload) de nodos y scripts.

### Autoload

Autoload puede ser una escena or un script que hereda de un Nodo (un Nodo será creado y se le asignará el script). Se agregan al proyecto mediante el menú "Scene" -> "Project Settings" -> pestaña "AutoLoad".

Cada autoload necesita un nombre. Este nombre será el nombre del nodo, y el nodo siempre será agregado al viewport raíz antes de que cualquier escena sea cargada.

<p align="center"><img src="images/singleton.png"></p>

Esto significa, que para un singleton llamado "playervariables", cualquier nodo puede accederlo pidiendo:

```python

var player_vars = get_node("/root/playervariables")

```

### Scene Switcher

Este pequeño tutorial explicará cómo hacer un cambiador de escenas (scene switcher) usando autoload.
Primero descarga el template desde aquí: [autoload.zip](media/autoload.zip), y ábrelo.

Dos escenas están presentes, scene_a.scn y scene_b.scn en este proyecto que no presenta más elementos. Ambas son idénticas y contienen un botón conectado a un callback para ir a la otra escena. Cuando el proyecto es ejecutado, comienza en scene_a.scn. Sin embargo, ésto no hace nada y al presionar el botón, mismo no funciona.

### global.gd

Antes que nada, crea un script global.gd. La manera más sencilla para crear un recurso desde cero es desde la pestaña de recursos:

<p align="center"><img src="images/newscript.png"></p>

Save the script to a file global.gd:

<p align="center"><img src="images/saveasscript.png"></p>


The script should be opened in the script editor. Next step will be adding it to autoload, for this, go to: Scene -> Project Settings -> AutoLoad and add a new autoload with name "global" that points to this file:

<p align="center"><img src="images/addglobal.png"></p>

Now, when any scene is run, the script will be always loaded.
So, going back to it, In the _ready() function, the current scene will be fetched. Both the current scene and global.gd are children of root, but the autoloaded nodes are always first. This means that the last child of root is always the loaded scene.

Also, make sure that global.gd extends from Node, otherwise it won't be loaded.

```python

extends Node

var current_scene = null

func _ready():
        var root = get_tree().get_root()
        current_scene = root.get_child( root.get_child_count() -1 )

```

Next, is the function for changing scene. This function will erase the current scene and replace it by the requested one:

```python

func goto_scene(scene):
        # remove current scene from root and enqueue it for deletion
        # (when deleted, it will be removed)
        current_scene.queue_free()

        # load and add new scene to root
        var s = ResourceLoader.load(scene)
        current_scene = s.instance()
        get_tree().get_root().add_child(current_scene)

```

Finally, all that is left is to fill the empty functions in scene_a.gd and scene_b.gd:

```python
#add to scene_a.gd

func _on_goto_scene_pressed():
        get_node("/root/global").goto_scene("res://scene_b.scn")

```

and

```python
#add to scene_b.gd

func _on_goto_scene_pressed():
        get_node("/root/global").goto_scene("res://scene_a.scn")

```

Finally, by running the project it's possible to switch bewtween both scenes y pressing the button!

(To load scenes with a progress bar, check out the next tutorial, [Background Loading](Background loading))








