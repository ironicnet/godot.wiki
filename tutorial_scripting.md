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

E intente hacer que se vea como esta, en el editor 2D, asi tiene sentido:

<p align="center"><img src="images/scriptsceneimg.png"></p>

Finalmente, guarde la escena, un adecuado nombre deberia ser "sayhello.scn"

#### Adding a Script

Select the Panel node, then press the "Add Script" Icon as follows:

<p align="center"><img src="images/addscript.png"></p>

The script creation diallog will popup. This dialog allows to select the language, class name, etc. 
GDScript does not use class names in script files, so that field is not editable.
The script should inherit from "Panel" (as it is meant to extend the node, which is of Panel type, this is automatically filled anyway).
Select the filename for the script (if you saved the scene previously, one will be automatically generated as sayhello.gd) and push "Create":

<p align="center"><img src="images/scriptcreate.png"></p>

Once this is done, the script will be created and added to the node. You can see this both as an extra icon in the node, as well as in the script property:

<p align="center"><img src="images/scriptadded.png"></p>


To edit the script, pushing the icon above should do it (although, the UI will take you directly to the Script editor screen). So, here's the template script:

<p align="center"><img src="images/script_template.png"></p>

There is not much in there. The "_ready()" function is called when the node (and all it's children) entered the active scene. (Remember, It's not a constructor, the constructor is "_init()" ). 


#### The Role of the Script

A script basically adds a behavior to a node. It is used to control the node functions as well as other nodes (children, parent, siblings, etc). The local scope of the script is the node (just like in regular inheritance) and the virtual functions of the node are captured by the script.

<p align="center"><img src="images/brainslug.jpg"></p>

#### Handling a Signal

Signals are used mostly in GUI nodes, (although other nodes have them too). Signals are "emitted" when some specific kind of action happens, and can be connected to any function of any script instance. In this step, the "pressed" signal from the button will be connected to a custom function.

There is a GUI for connecting signals, just select the node and press the "Signals" button:

<p align="center"><img src="images/signals.png"></p>

Which will show the list of signals a Button can emit.

<p align="center"><img src="images/button_connections.png"></p>

But this example will not use it. We don't want to make things *too* easy. So please close that screen!
In any case, at this point it is clear that that we are interested in the "pressed" signal, so instead of doing it with the visual interface, the connection will be done using code. 

For this, there is a function that is probably the one that Godot programmers will use the most, this is [get_node](class_node#get_node)(). This function uses paths to fetch nodes in the current tree or anywhere in the scene, relative to the node holding the script.

To fetch the button, the following must be used:

```python

get_node("Button")

```

So, next, a callback will be added for when a button is pressed, that will change the label's text:

```python

func _on_button_pressed():	
	get_node("Label").set_text("HELLO!")

```

Finally, the button "pressed" signal will be connected to that callback in _ready(), by using [connect](class_object#connect)().

```python

func _ready():
	get_node("Button").connect("pressed",self,"_on_button_pressed")
```

The final script should look like this:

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

Running the scene should have the expected result when pressing the button:

<p align="center"><img src="images/scripthello.png"></p>








 --- //[Juan Linietsky](reduzio@gmail.com) 2013/12/08 07:54//