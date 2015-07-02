# Un Simple Juego 2D (Pong!)

### Pong
En este simple tutorial, se creará un juego básico de Pong. Hay muchos ejemplos más complejos en los demos incluidos con el motor, pero este debería introducirte en la funcionalidad básica de un juego 2D.

### Assets

Algunos assets son incluidos en este tutorial, [la barra, la bola y la división](media/pong_assets.zip)

### Configurar la Escena

Por motivo de los viejos tiempos, el juego estará en 640x400 píxeles de resolución. Esto puede ser configurado en las Configuraciones del Proyecto (ver tutorial anterior). El color de fondo por defecto debe ser ajustado a negro:

<p align="center"><img src="images/clearcolor.png"></p>

Crea un nodo [Node2D](class_node2d) como la raíz del proyecto. Node2D es el tipo base para el motor 2D. Después de esto, agrega algunos Sprites (nodo [Sprite](class_sprite)) y ajusta cada uno a su textura correspondiente. El diseño de la escena final debería verse similar a esto (nota: la bola esta en el medio!): 

<p align="center"><img src="images/pong_layout.png"></p>

El árbol de la escena, debería entonces verse similar a esto:
<p align="center"><img src="images/pong_nodes.png"></p>

Guarda la escena como "pong.scn" y déjala como la escena principal en las propiedades del proyecto.

### Configurar los Input Actions

Hay varios métodos de entrada para los juegos de vídeo... Teclado, Joypad, Mouse, Touchscreen (Multitouch). sin embargo este es un pong. Solo la entrada que importa es para que los pads vallan de arriba hacia abajo.

manejar todos los posibles métodos de entrada puede ser muy frustrante y toma un montón de código. El echo que muchos juego permitan la personalización del control es peor. Para esto, Godot creó el "Input Actions". Una acción es definida, entonces, se añaden los métodos de entrada que la gatilla.

Abre el dialogo de las propiedades del proyecto, de nuevo, pero esta vez cámbiate a la pestaña "Input Map".
En ella, agrega 4 acciones: left_move_up","left_move_down","right_move_up","right_move_down". Asigna las teclas que tu desees. A/Z para los left y Up/Down para los right, así las teclas deberían funcionar en varios casos.

<p align="center"><img src="images/inputmap.png"></p>


### Script

Crea un script para el nodo raíz de la escena y ábrelo (debería haber sido explicado en el anterior tutorial!). El script heredará de Nodo2D:

```python
extends Node2D

func _ready():
	pass

```
Dentro de _ready(), dos cosas se harán. La primera es activar "_process(delta)" y lo segundo almacenar algunos valores útiles. Tales valores son la dimensión de la pantalla (screen_size) y el pad (pad_size):

```python

extends Node2D

var screen_size
var pad_size

func _ready():
	screen_size = get_viewport_rect().size
	pad_size = get_node("left").get_texture().get_size()
	set_process(true) #activa la ejecución de _process(delta)

```
Entonces, algunas variables usadas en el juego serán agregadas a continuación de *var pad_size*:

```python

#velocidad de la bola (en píxeles/segundos)
var ball_speed = 80

#dirección de la bola (un vector normal)
var direction = Vector2(-1,0)

#constante para la velocidad del pad (también en píxeles/segundos)
const PAD_SPEED = 150

```

Finalmente, la función _process:

```python
func _process(delta):
```
Obtén algunos valores útiles para los cómputos.  Lo primero es la posición de la bola (del nodo), lo segundo es los rectángulos (Rect2) de los pads. Los Sprites por defecto centran las texturas, así que un pequeño ajuste, size/2, debe ser agregado dentro de _process(delta).

```python

	var ball_pos = get_node("ball").get_pos()
	var left_rect = Rect2( get_node("left").get_pos() - pad_size/2, pad_size )
	var right_rect = Rect2( get_node("right").get_pos() - pad_size/2, pad_size )
```

ya que la posición de la bola fue obtenida, integrarla debería ser simple:

```python
	ball_pos+=direction*ball_speed*delta
```
Entonces, ahora que la bola tiene una nueva posición, debería ser revisado en contra de todo. Primero, el piso y el techo:

```python

	if ( (ball_pos.y<0 and direction.y <0) or (ball_pos.y>screen_size.y and direction.y>0)):
		direction.y = -direction.y
```

Si uno de los pad la tocó, le cambia la dirección e incrementa su velocidad un poco.

```python
	if ( (left_rect.has_point(ball_pos) and direction.x < 0) or (right_rect.has_point(ball_pos) and direction.x > 0)):
		direction.x=-direction.x
		ball_speed*=1.1
		direction.y=randf()*2.0-1
		direction = direction.normalized()

```

Si la bola sale fuera de la pantalla, finaliza el juego. El juego se reinicia:

```python
	if (ball_pos.x<0 or ball_pos.x>screen_size.x):
		ball_pos=screen_size*0.5 #la bola se va al centro de la pantalla
		ball_speed=80
		direction=Vector2(-1,0)
```

Una vez que todo se hizo con la bola, el nodo es actualizado con la nueva posición:

```python
	get_node("ball").set_pos(ball_pos)
```

Solo actualiza los pads de acuerdo a la entrada del jugador. La clase Input es realmente útil acá:

```python

	#mover pad izquierdo
	var left_pos = get_node("left").get_pos()
	
	if (left_pos.y > 0 and Input.is_action_pressed("left_move_up")):
		left_pos.y+=-PAD_SPEED*delta
	if (left_pos.y < screen_size.y and Input.is_action_pressed("left_move_down")):
		left_pos.y+=PAD_SPEED*delta
		
	get_node("left").set_pos(left_pos)
		
	#mover pad derecho
	var right_pos = get_node("right").get_pos()
	
	if (right_pos.y > 0 and Input.is_action_pressed("right_move_up")):
		right_pos.y+=-PAD_SPEED*delta
	if (right_pos.y < screen_size.y and Input.is_action_pressed("right_move_down")):
		right_pos.y+=PAD_SPEED*delta
		
	get_node("right").set_pos(right_pos)
	
```	 

Y eso es todo, un simple Pong fue escrito con algunas líneas de código.