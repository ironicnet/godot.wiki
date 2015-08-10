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

Guarda el script en el archivo global.gd:

<p align="center"><img src="images/saveasscript.png"></p>


El script debe abrirse en el editor de scripts. El próximo paso será agregarlo al autoload. Para ello, ve a: "Scene" -> "Project Settings" -> "AutoLoad" y agrega un nuevo autoload con el nombre "global" apuntando a este archivo:

<p align="center"><img src="images/addglobal.png"></p>

Ahora, cuando la escena es ejecutada, el script siempre será cargado.
De modo que volviendo a éste, en la función _ready(), la escena actual será recuperada. Ambas escenas, la actual y global.gd, son hijas de la raíz, pero los nodos autoloaded siempre están primero. Esto significa que el último hijo de la raíz es siempr la escena cargada.

Además, asegúrate de que global.gd se extienda desde nodo. De modo contrario no será cargada.

```python

extends Node

var current_scene = null

func _ready():
        var root = get_tree().get_root()
        current_scene = root.get_child( root.get_child_count() -1 )

```

A continuación, está la función para cambiar de escena. Esta función borrará la escena actual y la reemplazará por la especificada:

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

Finalmente, todo lo que resta es rellenar las funciones vacías en scene_a.gd y scene_b.gd:

```python
#add to scene_a.gd

func _on_goto_scene_pressed():
        get_node("/root/global").goto_scene("res://scene_b.scn")

```

y

```python
#add to scene_b.gd

func _on_goto_scene_pressed():
        get_node("/root/global").goto_scene("res://scene_a.scn")

```

Ahora, al ejecutar el proyecto es posible cambiar entre ambas escenas presionando el botón!

(Para cargar escenas con una barra de progreso, visita el próximo tutorial, [Carga en sgundo plano](Carga en sgundo plano))








