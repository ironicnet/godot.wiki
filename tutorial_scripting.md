# Scripting (Editando)

### Introducción

Mucho se ha dicho de herramientas que permiten a los usuarios crear videojuegos sin programación. Ha sido un sueño para muchos desarrolladores independientes crear juegos sin aprender como codificar. Esta necesidad ha existido por mucho tiempo, incluso dentro de empresas, donde los diseñadores de juegos desean tener más control del flujo del juego.

Muchos productos han sido lanzados prometiendo un entorno sin programación, pero el resultado es a menudo incompleto, muy complejo o ineficiente comparado con el tradicional código. Como resultado, la programación está aquí para quedarse por un largo tiempo. De hecho, la dirección general en el motor del videojuego ha sido agregar herramientas que intenten reducir la cantidad de código que se necesita para escribir tareas especificas, para acelerar el desarrollo.

En este sentido, Godot ha tomado algunas decisiones útiles de diseño para alcanzar esa meta. Lo primero y más importante es el sistema de escenas. El objetivo de éste no es tan obvio al principio, pero trabaja bien después. Es decir, le quita a los programadores la responsabilidad de la arquitectura de código.

Cuando se diseñan juegos usando el sistema de escenas, el proyecto entero es fragmentado en escenas *complementarias* (no individuales en sí). Las escenas complementan a otra, en vez de existir por separado. 
Habrá un montón de ejemplos sobre esto más adelante, pero es muy importante que lo recuerdes.

Para aquellos con una buena cantidad de conocimientos de programación, esto significa un patrón de diseño diferente a MVC. Godot promete eficiencia a costa de abandonar los hábitos del MVC, que se sustituyen por el patrón *escenas como complementos*.

Godot además usa el patrón [extend](http://c2.com/cgi/wiki?EmbedVsExtend) para el scripting, esto significa que los scripts extienden a todas las clases disponibles en el motor.


### GDScript

[GDScript](gdscript) (click en el link para referencia) es un lenguaje de scripting de tipado dinámico dentro de Godot. Fue diseñado con los siguientes objetivos:

* El primero y más importante, hacerlo simple, familiar y tan fácil de aprender como sea posible.
* Crear código legible y libre de errores. La sintaxis es principalmente tomada de Python.

Los programadores generalmente toman algunos días en aprenderlo, y en dos semanas sentirse cómodos con él.

Aunque como con muchos lenguajes de tipado dinámico, el aumento de la productividad (el código es fácil de aprender, rápido de escribir, sin complicaciones, etc.) está balanceado con una penalización en el rendimiento, pero el código más crítico ya está escrito en C++ en el motor (operaciones con vectores, física, matemática, indexación, etc.), lo que hace que el rendimiento resultante sea más que suficiente para la mayoría de los tipos de videojuegos.

En este caso, si más rendimiento es requerido, las secciones críticas pueden ser escritas en C++ y expuestas transparentemente al script. Esto permite remplazar una clase GDScript con una en C++ sin alterar el resto del videojuego.

### Codificando una Escena

Antes de continuar, por favor asegúrate de leer la referencia a [GDScript](gdscript). Es un lenguaje simple y la referencia es corta, no debería tomarte más de algunos minutos en echarle un vistazo.


#### Configurar la Escena

En este tutorial se programará una simple escena GUI. Usa el Diálogo de agregar nodos para crear la siguiente jerarquía, con los siguientes nodos:

*  Panel
    * Label
    * Button

Esto debería verse como en este árbol de escena:

<p align="center"><img src="images/scriptscene.png"></p>

E intente hacer que se vea como esto, en el editor 2D, así tendrá sentido:

<p align="center"><img src="images/scriptsceneimg.png"></p>

Finalmente, guarde la escena, un adecuado nombre podría ser "sayhello.scn"

#### Agregando un Script

Seleccione el nodo Panel, entonces presione el icono "Add Script" como se muestra:

<p align="center"><img src="images/addscript.png"></p>

El diálogo de creación de script aparecerá. Este diálogo permite seleccionar el lenguaje, el nombre de la clase, etc. GDScript no usa nombres de clases en los archivos de script, así que ese campo no es editable.
El script debería heredar de "Panel" (ya que está destinado a extender el nodo, que es de tipo Panel, este es declarado automáticamente).
Escoje el nombre del archivo para el script (si tú guardaste la escena anteriormente, se le generará uno automáticamente como sayhello.gd) y pulse "Create":


<p align="center"><img src="images/scriptcreate.png"></p>

Una ves hecho esto, el script será creado y agregado al nodo. Tú puedes ver esto tanto como un icono extra en el nodo, como también en la propiedad script:

<p align="center"><img src="images/scriptadded.png"></p>

Para editar el script, pulse el icono de script de arriba (la interfaz de usuario le llevará directamente a la pantalla del editor de script). Entonces aquí:

<p align="center"><img src="images/script_template.png"></p>

No hay mucho, La función "_ready()" es llamada cuando el nodo (y todos sus hijos) entran en la escena activa. (Recuerda, Esto no es un constructor, el constructor es "_init()").

#### El Rol del Script

Un script básicamente agrega un comportamiento al nodo. Es usado para controlar las funciones del nodo como también otros nodos (hijos, padres, hermanos, etc.). El contexto local del script es el nodo (tal cual como en una herencia regular) y las funciones virtuales del nodo son capturadas por el script.

<p align="center"><img src="images/brainslug.jpg"></p>

#### Manipulando una Señal

Las señales son usadas en su mayoría en los nodos de GUI, (aunque otro nodos también las tienen). Las señales son "emitidas" cuando algún tipo de acción especifica sucede, y puede ser conectada a cualquier función de cualquier instancia del script. En este paso, la señal "pressed" del Button será conectada a una función personalizada.

Hay una interfaz para conectar señales, solo selecciona el nodo y presiona el botón "Signals":

<p align="center"><img src="images/signals.png"></p>

el cual mostrará la lista de señales que un Button puede emitir.

<p align="center"><img src="images/button_connections.png"></p>

Pero este ejemplo no lo uses. Nosotros no queremos hacer cosas *tan* fáciles. Entonces, por favor, ¡cierra esa pantalla!.

En cualquier caso, en este punto es claro que nosotros estamos interesados en la señal "pressed", entonces en vez de hacerlo con la interfaz visual, la conexión será hecha usando código.

Para esto hay una función que probablemente es la única que los programadores de Godot usaran más, ésta es [get_node](class_node#get_node)(). Esta función usa rutas para traer nodos en el árbol actual o de cualquier parte de la escena, relativa al nodo que mantiene el script.

Para traer el Button, lo siguiente debe ser usado:

```python

get_node("Button")

```

Entonces, a continuación, un callback podrá ser agregado para cuando un Button sea presionado, que cambiará el texto del Label:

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

Ejecutando la escena debería tener el resultado esperado cuando presione el Button:

<p align="center"><img src="images/scripthello.png"></p>

<br>
[Anterior](https://github.com/ironicnet/godot/wiki/tutorial_instancing_2)
&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;
[Siguiente](https://github.com/ironicnet/godot/wiki/tutorial_scripting_2)