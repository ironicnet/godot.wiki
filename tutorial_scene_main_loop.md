# SceneTree (Árbol de Escena)

### Introducción

Acá es donde las cosas empiezan a ponerse abstractas, pero no entres en pánico, ya que no hay realmente más profundidad que esto. En tutoriales anteriores, todo gira alrededor del concepto de Nodos, las escenas están hechas de ellos, y se activan una ves entran en la _Scene Tree_.

Esto merece ir un poco más profundo. De echo, incluso, el sistema de escena no es un componente base de Godot, ya que es posible saltarlo y hacer un script (o código C++) que se comunique directamente al [Servidor](tutorial_servers). Pero hacer un juego de esa manera podría conllevar un montón de trabajo y está reservado para otros usos.

### MainLoop (Ciclo Principal)

La manera en que Godot trabaja internamente es la siguiente. Está la clase [OS](class_os), que es la única instancia que se ejecuta al comienzo. después, todos los controladores, servidores, lenguajes de script, el sistema de escena, etc, son cargados.
Cuando la inicialización ha completado, la [OS](class_os) necesita ser suministrada a un [MainLoop](class_mainloop) para ejecutarse. Hasta este punto todo es trabajo interno (tu puedes revisar el código fuente del archivo main/main.cpp si alguna ves estas interesado en ver como este trabaja internamente).

El programa de usuario, o juego, comienza en el MainLoop, Esta clase tiene muchos métodos, para inicialización, idle (llamadas para el sincronizado de frames), fixed (llamadas para el sincronizado de la física), e input. De nuevo, esto es realmente de bajo nivel y cuando haces juegos en Godot, escribir tu propio MainLoop ni siquiera tiene sentido.

### SceneTree (Árbol de Escena)

Una de las formas de explicar como trabaja Godot, es que es un motor de alto nivel sobre un middleware (capa de software intermedia) de bajo nivel. El sistema de escena es el motor del juego, mientras que la clase [OS](class_os) y servidores son la API de bajo nivel.

En cualquier caso, el sistema de escena ofrece su propio ciclo principal al OS, [SceneTree](class_scenetree).
Este es automáticamente instanciado y configurado cuando se ejecuta una escena, no necesitas hacer ningún trabajo extra.

Es importante saber que esta clase existe porque tiene algunos usos importantes:

* Este contiene el [Viewport](class_viewport) raíz, cuando una escena es abierta por primera vez, es agregada como un hijo de este, para convertirse en parte de la _Scene Tree_ (más sobre esto después)
* Contiene la información sobre los grupos, y tiene los medios para llamar a todos los nodos en un grupo, u obtener una lista de ellos.
* Contiene algunas funcionalidades de estados globales, como la configuración del modo de pausa, o salida del proceso.

Cuando un nodo es parte de la Scene Tree, el singleton [SceneTree](class_scenemainloop) puede ser obtenido simplemente llamando a [Node.get_tree](class_node#get_tree)().

### Viewport Raíz

El [Viewport](class_viewport) raíz está siempre en la parte superior de la escena, desde un nodo, puede ser obtenido de dos diferentes formas:

```python
    get_tree().get_root() # acceso vía scenemainloop
    get_node("/root") # acceso vía ruta absoluta
```

Este nodo contiene el viewport principal, todo lo que es un hijo de un [Viewport](class_viewport) es dibujado dentro de él por defecto, por lo que hace sentido que la parte superior de todos los nodos sea siempre un nodo de este tipo, de otra forma, nada podría ser visto!.

Mientras otros viewports pueden ser creados en la escena (para un efecto de pantalla separada y tal), este es el único que nunca es creada por el usuario. Es creado automáticamente dentro de la SceneTree.

### Árbol de Escena

Cuando un nodo es conectado, directamente o indirectamente, al viewport raíz, este se convierte en parte de la _Scene Tree_. es decir, como expliqué en tutoriales anteriores, tendrá las llamadas _enter_tree() y _ready() (como también _exit_tree()) 

<p align="center"><img src="images/activescene.png"></p>

Cuando los nodos entrar al _Scene Tree_, ellos se activan. Ellos tienen acceso a todo lo que necesiten procesar, tienen el input, la visualización 2D y 3D, notificaciones, tocar sonidos, grupos, etc. Cuando son removidos de la _Scene Tree_, se pierden.

### Orden del Arbol

Muchas operaciones de nodos en Godot, como dibujar 2D, procesar u obtener notificaciones son hechas en el orden del arbol. es decir, que padres y hermanos con menos orden serán notificados antes que el nodo actual.

<p align="center"><img src="images/toptobottom.png"></p>

### "Activación" por entrar al _Scene Tree_ en detalle

1. Una escena es cargada desde el disco o creada por un script
2. El nodo root de esa escena (solo un root, ¡recuerdas?) es agregado ya sea como un hijo del Viewport "raíz" (de SceneTree), o a cualquier hijo o sub-hijo de él.
3. Todo nodo de la escena agregada recientemente, recibirá la notificación "enter_tree" ( llamada a _enter_tree() en GDScript) en orden de arriba hacia abajo.
4. Una notificación extra, "ready" ( llamada a _ready() en GDScript) es provista por comodidad, cuando un nodo y todos sus hijos están dentro de la escena activa.
5. Cuando una escena (o parte de ella) es removida, reciben la notificación "exit scene"  ( llamada a _exit_tree() en GDScript) en orden de abajo hacia arriba.