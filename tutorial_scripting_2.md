# Scripting (Cotinuación)

### Procesamiento

Muchas acciones en Godot son lanzadas por callbacks o funciones virtuales, así que no hay necesidad de comprobar en el código escrito a cada momento. Adicionalmente, se puede hacer mucho con los Animation Players (Reproductores de animación).

Sin embargo, todavía es un caso muy común tener un proceso de script en cada frame. hay dos tipos de procesamiento, procesamiento idel (inactivo) y procesamiento fixed (fijo)

El procesamiento Idle  es activado con la funcion [Node.set_process](class_node#set_process)(). yá activado, el callback [Node._process](class_node#set_process)() podra ser llamada en cada frame. Ejemplo:

```python

func _ready():
	set_process(true)

func _process(delta):
	# dosomething...

```

El parámetro delta describe el tiempo que ha pasado (en segundo, en punto flotante) desde la anterior llamada a _process().

El procesamiento Fixed es similar, pero solo necesario para la sincronización con el motor de física.

Una forma simple de probar esto es crear una escena con un solo nodo Label, con el siguiente script:

```python 
extends Label

var accum=0

func _ready():
	set_process(true)

func _process(delta):
	accum+=delta
	set_text(str(accum))

```

Que permitirá mostrar un contador incrementándose en cada segundo.

### Grupos

Los nodos pueden ser agregados a grupos (tantos como desee por nodo). Esta es una característica simple pero útil para organizar escenas grandes. Hay dos formas de hacer esto, la primera es desde el UI, desde el boton Groups:

<p align="center"><img src="images/groups.png"></p>

Y la segunda desde código. Una ejemplo útil podría ser, por ejemplo, etiquetar las escenas que son enemigos.

```python 

func _ready():
	add_to_group("enemies")

```

De esta forma, si el jugador, sigilosamente dentro de una base secreta, es descubierto, todos los enemigos pueden ser notificados por medio de una alarma sonora, usando [SceneTree.call_group](class_scenemainloop#call_group)():

```python 

func _on_discovered():

	get_tree().call_group(0,"guards","player_was_discovered")

```

El anterior código llama a la función "player_was_discovered" a cada miembro del grupo "guards" 
Opcionalmente, es posible obtener la lista completa de nodos "guards" llamando a [SceneTree.get_nodes_in_group](class_scenemainloop#get_nodes_in_group)():

```python

var guards = get_tree().get_nodes_in_group("guards")

```
Mas sobre [SceneTree](class_scenemainloop) será agregado después.


### Notificaciones
Godot tiene un sistema de notificaciones. Este usualmente no es necesario usarlo desde código, ya que es de muy bajo nivel y funciones virtuales son provistas por muchos de ellos. Solo es bueno saber que existen. Simplemente agrega una función [Object._notification](class_object#_notification)() en tu script:


```python

func _notification(what):
     if (what==NOTIFICATION_READY):
        print("This is the same as overriding _ready()...")
     elif (what==NOTIFICATION_PROCESS):     
        var delta = get_process_time()
        print("This is the same as overriding _process()...")
        
```

La documentación de cada clase en el [class list](class_class_list) muestra las notificaciones que pueden recibir.
Sin embargo, de nuevo, para la mayoría de los casos el script proporciona funciones más simples sobrescribirles.

### Funciones Sobrescribirles

As mentioned before, it's better to use these functions. Nodes provide many useful overrideable functions, which are described as follows:

```python

func _enter_tree():
   pass # When the node enters the _Scene Tree_, it become acive and  this function is called. Children nodes have not entered the active scene yet. In general, it's better to use _ready() for most cases.

func _ready():
   pass # This function is called after _enter_tree, but it ensures that all children nodes have also entered the _Scene Tree_, and became active.
   
func _exit_tree():
   pass # When the node exists the _Scene Tree_, this function is called. Children nodes have all exited the _Scene Tree_  at this point and all became inactive.
   
func _process(delta):
   pass # When set_process() is enabled, this is called every frame

func _fixed_process(delta):
   pass # When set_fixed_process() is enabled, this is called every physics frame
   
func _paused():
   pass #Called when game is paused, after this call, the node will not receive any more process callbacks
   
func _unpaused():
   pass #Called when game is unpaused   
   
```

### Creating Nodes

To create a node from code, just call the .new() method, (like for any other class based datatype). Example:

```python
var s
func _ready():
   s = Sprite.new() # create a new sprite!
   add_child(s) #add it as a child of this node
```

To delete a node, be it inside or outside the scene, free() must be used:

```python
func _someaction():
   s.free() # immediately removes the node from the scene and frees it
```

When a node is freed, it also frees all it's children nodes. Because of this, manually deleting nodes is much simpler than it appears. Just free the base node and everything else in the sub-tree goes away with it.

However, it might happen very often that we might want to delete a node that is currently "blocked" this means, the node is emitting a signal or calling a function. This will result in crashing the game. Running Godot in the debugger often will catch this case and warn you about it.

The safest way to delete a node is by using [queue_free](class_node#queue_free)() instead. This erases the node during idle, safely.

```python
func _someaction():
   s.queue_free() # remove the node and delete it while nothing is happening
```

### Instancing Scenes

Instancing a scene from code is pretty easy and done in two steps. The first one is to load the scene from disk.

```python
var scene = load("res://myscene.scn") # will load when the script is instanced
```

Preloading it can be more convenient sometimes, as it happens at parse time.

```python
var scene = preload("res://myscene.scn") # will load when parsing the script
```

But 'scene' is still not a node containing subnodes. It's packed in a special resource called [PackedScene](class_packedscene). To create the actual node, the function [PackedScene.instance](class_packedscene#instance)() must be called. This will return the tree of nodes that can be added to the active scene:

```python
var node = scene.instance()
add_child(node)
```

The advantage of this two-step process is that a packed scene may be kept loaded and ready to use, so it can be used to create as many instances as desired. This is specially useful, for example, to instance several enemies, bullets, etc. quickly in the active scene.


    
