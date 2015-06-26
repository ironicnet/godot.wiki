# Scripting

### Introducción

Mucho se ha dicho de herramientas que permiten a los usuarios crear video juegos sin programación. Ha sido un sueño para muchos desarrolladores independientes crear juegos sin aprender como codificar. Esta necesidad ha estado por mucho tiempo, incluso dentro de empresas, donde los diseñadores de juegos que tienen más control del flujo del juego.

Muchos productos han sido lanzados prometiendo un entorno sin programación, pero el resultado es a menudo incompleto, muy complejo o ineficiente comparado con el tradicional código. Como resultado, la programación esta aquí para quedarse por un largo tiempo. De hecho, la dirección general en el motor del juego ha sido agregar herramientas que intenten reducir la cantidad de código que se necesita para escribir tareas especificas, para acelerar el desarrollo.

En este sentido, Godot ha tomado algunas decisiones de diseño usables para alcanzar esa meta. Lo primero y mas importante es el sistema de escenas. El objetivo de este, no tan obvio al principio, pero que trabaja bien después. Es decir, para aliviar a los programadores de la responsabilidad de la arquitectura de código.

Cuando se diseñan juegos usando el sistema de escenas, el proyecto entero es fragmentado en escenas *complementarias* (no individuales en si). Las escenas complementan a otra, envés de partir por separado. 
Habrá un montón de ejemplos sobre esto más adelante, pero es muy importante que lo recuerde.

Para aquellos con una buena cantidad de conocimientos de programación, esto significa un patrón de diseño diferente a MVC. Godot promete eficiencia a costa de abandonar los hábitos del MVC, que se sustituyen por el patrón *escenas como complementos*.

Godot además usa el patrón [extend](http://c2.com/cgi/wiki?EmbedVsExtend) para el scripting, significa que los scripts se extienden de todas las clases disponibles en el motor.


### GDScript

[GDScript](gdscript) (click en el link para referencia) es un lenguaje de scripting dinámicamente tipado 
que encaja dentro de Godot. Fue diseñado con los siguientes objetivos:

* Los primero y mas importante, hacerlo simple, familiar y tan fácil de aprender como sea posible.
* Crear código legible y libre de errores. La sintaxis es principalmente tomada de Python.

Los programadores generalmente toman algunos días en aprenderlo, y en dos semanas sentirse confortables con él.

Aunque como con muchos lenguajes dinámicamente tipados, la mayor productividad (código es fácil de aprender, rápido de escribir, sin complicaciones, etc.) está balanceada con una penalización en el rendimiento, pero más código crítico ya está escrito en C++ en el motor (operaciones con vectores, física, matemática, indexación, etc.), hace que el rendimiento resultante sea más que suficiente para la mayoría de los tipos de juegos.

En este caso, si más rendimiento es requerido, las secciones críticas pueden ser escritas en C++ y expuestas transparentemente al script. Esto permite remplazar una clase GDScript con una en C++ sin alterar el resto del juego.

### Codificando una Escena

Antes de continuar, por favor asegúrate de leer la referencia a [GDScript](gdscript). Es un lenguaje simple y la referencia es corta, no debería tomarte más de algunos minutos en mirarlo.


#### Configurar la Escena

Este tutorial empresará por programar una simple escena GUI. Usa el Dialogo de agregar nodo para crear la siguiente jerarquia, con los siguientes nodos:

*  Panel
    * Label
    * Button

Esto debería verse como en este árbol de escena:

<p align="center"><img src="images/scriptscene.png"></p>

E intente hacer que se vea como esto, en el editor 2D, así tiene sentido:

<p align="center"><img src="images/scriptsceneimg.png"></p>

Finalmente, guarde la escena, un adecuado nombre deberia ser "sayhello.scn"

#### Agregando un Script

Seleccione el nodo Panel, entonces presione el icono "Add Script" como muestra:

<p align="center"><img src="images/addscript.png"></p>

El dialogo de creación de script aparecerá. Este dialogo permite selecciona el lenguaje, el nombre de la clase, etc. GDScript no usa nombres de clases en los archivos de script, así que ese campo no es editable.
El script debería heredar de "Panel" (ya que está destinado a extender el nodo, que es de tipo Panel, este es declarado automáticamente).
Escoja el nombre del archivo para el script (si tu guardaste la escena anteriormente, se le generará una automáticamente como sayhello.gd) y pulse "Create":


<p align="center"><img src="images/scriptcreate.png"></p>

Una ves echo esto, el script será creado y agragado al nodo. tu puedes ver esto tanto como un icono extra en el nodo, como también en la propiedad script:

<p align="center"><img src="images/scriptadded.png"></p>

Para editar el script, pulser el icono de arriba debería hacerlo (si bien, la interfaz de usuario le llevará directamente a la pantalla del editor de script). Entonces, aquí:

<p align="center"><img src="images/script_template.png"></p>

No hay mucho allí, La función "_ready()" es llamada cuando el nodo (y todos sus hijos) entran en la escena activa. (Recuerda, Esto no es un constructor, el constructor es "_init()").

#### El Rol del Script

Un script básicamente agrega un comportamiento al nodo. es usado para controlar las funciones del nodo como también otros nodos (hijos, padres, pares, etc). El contexto local del script es el nodo (tal cual como en una regular herencia) y las funciones virtuales del nodo son capturadas por el script.

<p align="center"><img src="images/brainslug.jpg"></p>

#### Manipulando una Señal

Señales son usadas en su mayoría en los nodos de GUI, (aunque otro nodos también tienen). Las señales son "emitidas" cuando algun tipo de accion especifica pasa, y puede ser conectado a cualquier funcion de cualquier instancia de script. En este paso, la señal "pressed" del Button será conectada a una función personalizada.

Hay una Interfaz para conectar señales, solo selecciona el nodo y presiona el botón "Signals":

<p align="center"><img src="images/signals.png"></p>

Cual mostrará la lista de señales que un Button puede emitir

<p align="center"><img src="images/button_connections.png"></p>

Pero este ejemplo no lo uses. Nosotros no queremos hacer cosas *tan* fáciles. Entonces por favor cierra esa pantalla!.
En cualquier caso, en este punto es claro que nosotros estamos interesados en la señal "pressed", entonces en ves de hacerlo con la interfaz visual, la conexión será hecha usando código.

Para esto, hay una función que probablemente es la única que los programadores de Godot usaran más, esta es [get_node](class_node#get_node)(). Esta función usa rutas para traer nodos en el árbol actual o de cualquier parte de la escena, relativa al nodo que mantiene el script.

Para traer el Button, lo siguiente debe ser usado:

```python

get_node("Button")

```

Entonces, al lado, un callback podra ser agregado para cuando un Button es precionado, que cambiara el texto del Label:

```python

func _on_button_pressed():	
	get_node("Label").set_text("HELLO!")

```

Finalmente, la señal "pressed" del Button será conectada a ese callback en _ready(), usando [connect](class_object#connect)().

```python

func _ready():
	get_node("Button").connect("pressed",self,"_on_button_pressed")
```

El script final debería verse así:

```python


extends Panel

# member variables here, example:

# var a=2
# var b="textvar"

func _on_button_pressed():
	get_node("Label").set_text("HELLO!")

func _ready():
	get_node("Button").connect("pressed",self,"_on_button_pressed")


```

Corriendo la escena debería tener el resultado esperado cuando presione el Button:

<p align="center"><img src="images/scripthello.png"></p>

 --- //[Juan Linietsky](reduzio@gmail.com) 2013/12/08 07:54//