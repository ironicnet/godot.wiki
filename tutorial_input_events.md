# InputEvent

### Qué es?

Manejar la entrada es usualmente complejo, no importa el sistema operativo o la plataforma. Para facilitar esto un poco, un tipo especial incorporado es provisto, [InputEvent](class_inputevent). Este tipo de dato puede ser configurado para contener muchos tipos de eventos de entrada. Los Eventos de Entrada recorren a través del motor y pueden ser recibidos en múltiples lugares, dependiendo del propósito.

### Como trabajan?

Todo evento de entrada es originado desde el usuario/jugador (incluso es posible generar un InputEvent y alimentar luego de vuelta al motor, cual es útil para gestos). El objeto OS para cada plataforma leerá eventos desde el dispositivo, luego alimenta al MainLoop. Dado que [SceneTree](class_scenetree) es la implementación de MainLoop por defecto, los eventos son alimentados a él.

Pero el SceneTree no sabe que hacer con el evento, así que se lo pasará a los viewports, comenzando por el "root" [Viewport](class_viewport) (erl primer nodo del arbol de escena). El Viewport hace muchas cosas con la entrada recibida, el el siguiente orden:

<p align="center"><img src="images/input_event_flow.png"></p>

1. Primero, intentara alimentar la entrada del GUI, y ve si algun control puede recivirlo. Si es asi, la función virtual [Control._input_event](class_control#_input_event) de [Control](class_control) será llamado y la señal "input_event" será emitida (Esta función es re-implementable por el script que herede de él). Si el control quiere "consumir" el evento, iste llamará a [Control.accept_event](class_control#accept_event) y el evento no se propagará más.
2. Si el GUI no quiere el evento, la funcion estandar _input será ñña,ada in cualquier nodo con procesamiento de input activado (actívelo con [Node.set_process_input](class_node#set_process_input)) y sobrescrito con [Node._input](class_node#_input)). Si alguna función consume el evento, esta puede llamar a [SceneTree.set_input_as_handled()](class_scenetree#set_input_as_handled), y el evento no se propagará más.
3. Si hasta ahora, ninguno evento es consumido, el callback de entrada no manejado será llamado (actívelo con [Node.set_process_unhandled_input](class_node#set_process_unhandled_input)) y sobrescrito por [Node._unhandled_input](class_node#_unhandled_input)). Si alguna funcion consume el evento, este puede llamar a [SceneTree.set_input_as_handled()](class_scenetree#set_input_as_handled), y el evento no será propagado más.
4. Si ningún evento es deseado hasta aquí, y una [Camera](class_camera) es asignada al Viewport, un ray para el la física del mundo (en la dirección del ray desde el clic) será casteado. si este ray golpea un objeto, llamará a la función [CollisionObject._input_event](class_collisionobject#_input_event) en el objeto de la física relevante (cuerpos reviven este callback por defecto, pero areas no. Esto puede ser configurado a traves de las propiedades de [Area](class_area)).
5. Finalmente, si el evento fue desatendido, será pasado al siguiente Viewport en el arbol, o será ignorado.

### Anatomía del un InputEvent

[InputEvent](class_inputevent) es solo un tipo de base incorporado, no representa nada y solo contiene alguna informacion basica, como un ID de evento (que es incrementado por cada evento), el índice del dispositivo, etc.
InputEvent tienen un miembro "type". Asignándolo, puede convertirse en diferentes tipos de evento de entrada. Cada tipo de InputEvent tiene diferentes propiedades, de acuerdo a su rol.

Ejemplo de cambiar un tipo de evento.

```python
# crea el evento
var ev = InputEvent()
# asigna el índice de tipo
ev.type=InputEvent.MOUSE_BUTTON
# button_index está solo disponible para el tipo anterior
ev.button_index=BUTTON_LEFT
```

Hay muchos tipos de InputEvent, descritos en la tabla siguiente:


| Event | Type Index | Descripción |
|-------|------------|-------------|
|[InputEvent](class_inputevent)|NONE|Entrada de Evento Vacio|
|[InputEventKey](class_inputeventkey)|KEY|Contiene un scancode y un valor unicode, como también modificadores|
|[InputEventMouseButton](class_inputeventmousebutton)|MOUSE_BUTTON|Contiene la informacion de click, como un boton,  modificadores, etc.|
|[InputEventMouseMotion](class_inputeventmousemotion)|MOUSE_MOTION|Contiene la información de movimiento, como la relativa, absoluta posición y velocidad.|
|[InputEventJoystickMotion](class_inputeventjoystickmotion)|JOYSTICK_MOTION|Contiene la información del axis del Joystick/Joypad analogo.|
|[InputEventJoystickButton](class_inputeventjoystickbutton)|JOYSTICK_BUTTON|Contiene la información del botón del  Joystick/Joypad.|
|[InputEventScreenTouch](class_inputeventscreentouch)|SCREEN_TOUCH|Contiene la información de presionar/soltar del multi-touch. (solo disponible en dispositivos móviles)|
|[InputEventScreenDrag](class_inputeventscreendrag)|SCREEN_DRAG|Contiene la información de arrastre del multi-touch. (solo disponible en dispositivos móviles)|
|[InputEventAction](class_inputeventaction)|SCREEN_ACTION|Contiene una acción genérica. Esos eventos son a menudo generados por el programador como retroalimentación. (mas de esto a continuación)|


### Acciones

Un InputEvent puede o no representar una acción predefinida. Las Acciones son útiles porque ellas abstraen la entrada del dispositivo cuando se programa la lógica, esto permite:

* El mismo código trabaja en distintos dispositivos con diferentes entradas (Ej: Teclado en PC, Joypad en Consola)
* La Entrada puede ser configurada en ejecución.

Las acciones pueden ser creadas desde el menú "Project Settings" en la pestaña Actions. Si tu lees el [2D Game Tutorial](tutorial_2d), hay un ejemplo de como el editor de acción trabaja.

Cualquier evento tiene los métodos [InputEvent.is_action()](class_inputevent#is_action), [InputEvent.is_pressed()](class_inputevent#is_pressed) y [InputEvent.is_echo()](class_inputevent#is_echo).

Alternativamente, puede ser deseable suministrar al juego de vuelta con una acción en el código del juego (un buen ejemplo de esto es el detectar gestos). SceneTree (derivado desde el MainLoop) tiene un método para esto: [MainLoop.input_event(ev)](class_mainloop#input_event). Tu podrías normalmente usarlo así:

```python
var ev = InputEvent()
ev.type=InputEvent.ACTION
#asignado como move_left, presionado
ev.set_as_action("move_left",true) 

# retroalimentación
get_tree().input_event(ev)
```
### InputMap

Personalizar y re-mapiar entradas desde código es a menudo deseado. Si tu fujo de trabajo completo depende de acciones, el singleton [InputMap](class_inputmap) es ideal para reasignar o crear diferentes acciones en ejecucción. Este singleton no es grabado (debe ser modificado manualmente) y su estado se ejecuta desde la configuración del proyecto (engine.cfg). Por lo que cualquier sistema dinámico de este tipo necesita almacenar los ajustes en la forma en que el programador vea mejor.