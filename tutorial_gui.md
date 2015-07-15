# Tutorial GUI 

### Introducción

Si hay algo que más odian los programadores con pasión es programar interfaces gráficas para usuarios (GUI). Es aburrido, tedioso y no desafiante. Muchos aspectos empeoran las cosas tales como:

* La alineación de píxeles de los elementos de UI es dificultoso (para que se vea tal como el diseñador intenta).
* las UI cambian constantemente dado que problemas de diseño y usabilidad aparecen durante las pruebas.
* Manejar apropiadamente el dimensionado de la pantalla para diferentes resoluciones de pantalla.
* Animar muchos componentes de pantalla, lo hace ver menos estático.

Programar GUI es una de las principales causas de frustración del programador. Durante el desarrollo de Godot (y previas iteraciones del motor), muchas técnicas y filosofías para el desarrollo de UI fueron puestas en practica inmediatamente como, contenedores, anclas, código, etc. Esto siempre fue hecho como la meta principal de reducir el estrés que los programadores encaraban mientras juntaban las interfaces de usuario.

Al final, El subsistema UI resultante en Godot es una solución eficiente a este problema, y trabaja mezclando algunos enfoques diferentes. Mientras la curva de aprendizaje es un poco mas rápida que en otros kit de herramientas, los desarrolladores pueden juntar interfaces de usuario complejas en muy poco tiempo, compartiendo el mismo conjunto de herramientas con diseñadores y animadores.


### Control

El nodo básico para los elementos de UI es [Control](class_control) (aveces llamado "Widget" o "Box" en otras colecciones de herramientas). Cada nodo que provee la interfaz de usuario, funcionalmente desciende de él.

Cunado los controles son puestos en un árbol de escena como un hijo de otro control, coordina que (la posición y tamaño) estén siempre relativas al padre. Esto sienta las bases para la edición de interfaces de usuario complejas de forma rápida y visual.


### Entrada y Dibujo

Los controles reciben entradas de eventos por medio del callback [_input_event](class_control#_input_event)(). solo un control, el que está en foco, recibirá eventos de Teclado/joypad (ver [set_focus_mode](class_control#set_focus_mode)() y [grab_focus](class_control#grab_focus)()).

Los eventos del movimiento del mouse son recibidos por el control que está debajo del puntero del mouse. Cuando un control recibe un evento de un botón presionado, toda la secuencia de eventos de movimiento son recibidos por el control presionado hasta que el botón es soltado, incluso si el puntero se mueve fuera del limite del control.

Como cualquier clase que hereda de [CanvasItem](class_canvasitem) (Control), un callback [_draw](class_canvasitem#draw)() estará recibiendo al inicio y cada vez que el control necesite ser redibujado (los programadores necesitan llamar a [update](class_canvasitem#update)() para encolar el CanvasItem para redibujarlo). Si el control no es visible (otra propiedad de CanvasItem), el control no recibe ninguna entrada.

Pero en general, el programador no necesita tratar directamente con los eventos de dibujado y entrada cuando construye la UI, (Esto es más útil cuando crea controles personalizados). en lugar de esto, los controles emiten distintos tipos de senales con información contextualizada para cuando la acción ocurre. Por Ejemplo, un [Button](class_button) emite una señal "pressed" cuando es presionado, un [Slider](class_slider) emitirá un "value_changed" cuando sea arrastrado, etc.


### Mini tutorial de Controles personalizados

Antes de entrar a lo más profundo, crear un control personalizado puede ser una buena forma para hacerse una idea de como los controles funcionan. ya que ellos no son tan complejos como parecen.
Adicionalmente, incuso aunque Godot viene con una docena de controles para diferentes propósitos, pasa a menudo que es simplemente más fácil de alcanzar una funcionalidad específica mediante la creación de uno nuevo.

Para comenzar, crea un solo nodo en la escena. El nodo es de tipo "Control" y tiene una cierta área de la pantalla en el editor 2D, como este:

<p align="center"><img src="images/singlecontrol.png"></p>

Agrégale un script al nodo, con el siguiente código:

```python

extends Control

var tapped=false

func _draw():

	var r = Rect2( Vector2(), get_size() )
	if (tapped):
		draw_rect(r, Color(1,0,0) )
	else:
		draw_rect(r, Color(0,0,1) )

func _input_event(ev):

	if (ev.type==InputEvent.MOUSE_BUTTON and ev.pressed):
		tapped=true
		update()

```

Entonces corre la escena. Cuando el rectángulo es presionado/tocado, este irá de azul a rojo. La sinergia entre el evento y el dibujado es más o menos como la mayoría de los controles trabajan internamente.

<p align="center"><img src="images/ctrl_normal.png"></p>
<p align="center"><img src="images/ctrl_tapped.png"></p>

### UI Compleja

Como mencioné antes, Godot incluye docenas de controles listos para usar en una interfaz de usuario. tales controles están divididos en dos categorías. La primera es un pequeño conjunto de controles que trabajan bien para crear interfaces de usuarios de mucho juegos. La segunda (y muchos controles de este tipo) están pensados para interfaces de usuario complejas y estilos mínimos de piel uniforme. Una descripción se presenta de la siguiente manera para ayudar a entender cuál debe ser usado en este caso.

#### Controles de UI Simplificados

Este conjunto de controles es suficiente para muchos juegos, cuando interacciones complejas o formas de presentar la información no son necesarias. Poder ser skineado fácilmente con una textura regular.

*  [Label](class_label) : Nodo usado para mostrar texto.
*  [TextureFrame](class_textureframe) : Muestra una sola textura, cual puede ser escalada o mantenerla fija.
*  [TextureButton](class_texturebutton) : Muestra un simple botón con texturas para los estados como pressed, hover, disabled, etc, pueden ser cambiados.
*  [TextureProgress](class_textureprogress) : Muestra una sola barra de progreso con textura.

Adicionalmente, el reposicionamiento de los controles es mas eficiente ha hacerlo con anclas en este caso (ver el tutorial de [Tamaños y Anclas](tutorial_gui_repositioning) para mas información).  

En cualquier caso, pasará a menudo que incluso para un simple juego, más comportamientos de UI complejas serán requeridas. Un ejemplo de esto es un lista desplazable de elementos (para una tabla de altos puntajes, por ejemplo), cual necesita un [ScrollContainer](class_scrollcontainer) y un [VBoxContainer](class_vboxcontainer). Ese tipo de controles mas avanzados puede ser mesclado con los regulares sin problemas (son todos los controles de todos modos).

#### Controles de UI Compleja

El resto de los controles (y hay docenas de ellos!) estan pensados para otro conjunto de escenarios, los mas comunes: 


*  Juegos que requieren un UI complejo, como los PC RPGs, MMOs, estrategia, simuladores, etc.
*  Crear herramientas personalizadas de desarrollo para acelerar la creación de contenido
*  Crear un Plugin para el editor de Godot, para extender la funcionalidad del motor.

Reposicionar los controles de ese tipo de interfaces es mas comunmente echo con contenedores (ver el tutorial [Tamaños y Anclas](tutorial_gui_repositioning) para mas información)