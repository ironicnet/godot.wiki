# Scripting (Cotinuación)

### Procesamiento

Muchas acciones en Godot son lanzadas por callbacks o funciones virtuales, así que no hay necesidad de comprobar en el código escrito a cada momento. Adicionalmente, se puede hacer mucho con los Animation Players (Reproductores de animación).

Sin embargo, todavía es un caso muy común tener un proceso de script en cada frame. hay dos tipos de procesamiento, procesamiento idel (inactivo) y procesamiento fixed (fijo)

El procesamiento Idle  es activado con la funcion [Node.set_process](class_node#set_process)(). yá activado, el callback [Node._process](class_node#set_process)() podra ser llamada en cada frame. Ejemplo:

```python

func _ready():
	set_process(true)

func _process(delta):
	# hacer algo...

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

La documentación de cada clase en [class list](class_class_list) muestra las notificaciones que pueden recibir.
Sin embargo, de nuevo, para la mayoría de los casos el script proporciona funciones más simples sobrescribibles.

### Funciones Sobrescribibles

Como se mencionó antes, es mejor usar esas funciones. Los nodos proveen muchas funciones sobrescribibles útiles, que son descritas como sigue:

```python

func _enter_tree():
   pass # Cuando el nodo entra al _Scene Tree_, se activa y esta función es llamada. los nodos hijos no han entrado a la escena activa aun. En general, es mejor usar _ready() en algunos casos.

func _ready():
   pass # Esta función es llamada después de _enter_tree, pero se asegura que todos los nodos hijos hayan entrado al _Scene Tree_ y se activen
   
func _exit_tree():
   pass #Cuando el nodo existe en el _Scene Tree_, esta funcion es llamada. Todos los nodos hijos han salido de _Scene Tree_ en este punto y todos quedan inactivos.
   
func _process(delta):
   pass #Cuando set_process() es activado, este es llamado en cada frame.

func _fixed_process(delta):
   pass #Cuando set_fixed_process() es activado, este es llamado en cada frame de física.
   
func _paused():
   pass #Se llama cuando el juego es pausado, después de esta llamada, el nodo no recibirá ningún proceso de callbax más.
   
func _unpaused():
   pass #Se llama cuando el juego es resumido
   
```

### Creando Nodos

Para crear un nodo desde código, solo llama al método .new(), (como para cualquier otra clase basada en un tipo de dato). Ejemplo:

```python
var s
func _ready():
   s = Sprite.new() # crea un nuevo sprite!
   add_child(s) # agrégalo como un hijo de este nodo
```

Para eliminar un nodo, estando dentro o fuera de la escena, .free() debe ser usado:

```python
func _someaction():
   s.free() # inmediatamente remueve el nodo desde la escena y lo libera
```

Cuando un nodo es liberado, también libera todos sus nodos hijos. Porque de esto, manualmente eliminar nodos es mucho más simple de lo que parece. Solo libera el nodo base y todo lo demás en el sub-arbol se va con él.

Sin embargo, podría pasar muy a menudo que nosotros podríamos querer eliminar un nodo que actualmente esta "bloqueado", esto significa, que el nodo está emitiendo una señal o llamando a una función. Esto resultara en romper el juego. Corriendo Godot, en el Depurador a menudo capturará este caso y te alertará de él.

La forma segura de eliminar un nodo es usando [queue_free](class_node#queue_free)() en ves. Este borra el nodo durante su inactividad, con seguridad.

```python
func _someaction():
   s.queue_free() # remueve el nodo y lo elimina mientras nada este pasando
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


    
