# Un Simple Juego 2D (Pong!)

### Pong
En este simple tutorial, se creará un juego básico de Pong. Hay muchos ejemplos más complejos en los demos incluidos con el motor, pero este debería introducirte a la funcionalidad básica de un juego 2D.

### Assets

Algunos assets son incluidos en este tutorial, [la barra, la bola y la división](media/pong_assets.zip)

### Configurar la Escena

Por el motivo de los viejos tiempos, el juego estará en 640x400 píxeles de resolución. Esto puede ser configurado en las Configuraciones del Proyecto (ver tutorial anterior). El color de fondo por defecto debe ser ajustado a negro:

<p align="center"><img src="images/clearcolor.png"></p>

Crea un nodo [Node2D](class_node2d) como la raíz del proyecto. Node2D es el tipo base para el motor 2D. Después de esto, agrega algunos Sprites (nodo [Sprite](class_sprite)) y ajusta cada uno a su textura correspondiente. El diseño de la escena final debería verse similar a esto (nota: la bola esta en el medio!): 

<p align="center"><img src="images/pong_layout.png"></p>

El árbol de la escena, debería entonces verse similar a esto:
<p align="center"><img src="images/pong_nodes.png"></p>

Guarda la escena como "pong.scn" y déjala como la escena principal en las propiedades del proyecto.

### Configurar los Input Actions

Hay varios metodos de entrada para juegos de video... Teclado, Joypad, Mouse, Touchscreen (Multitouch). sin embargo este es un pong. Solo la entrada que importa es para que los pads vallan de arriba hacia abajo.

manejar todos los posibles métodos de entrada puede ser muy frustrante y toma un montón de código. El echo que muchos juego permitan la personalización del contol es peor. Para esto, Godot creó el "Input Actions". Una acción es definida, entonces, se añaden los métodos de entrada que la gatilla.

Abre el dialogo de las propiedades del proyecto, de nuevo, pero esta vez cámbiate a la pestaña "Input Map".
En ella, agrega 4 acciones: left_move_up","left_move_down","right_move_up","right_move_down". Asigna las teclas que tu desees. A/Z para los left y Up/Down para los right, así las teclas deberían funcionar en varios casos.

<p align="center"><img src="images/inputmap.png"></p>


### Script

Create a script for the root node of the scene and open it (should have been explained in the previous tutorial!). The script will inherit Node2D:

```python
extends Node2D

func _ready():
	pass

```

In the constructor, two things will be done. The first is to enable processing, and the second to store some useful values. Such values are the dimensions of the screen and the pad:

```python

extends Node2D

var screen_size
var pad_size

func _ready():
	screen_size = get_viewport_rect().size
	pad_size = get_node("left").get_texture().get_size()
	set_process(true)

```


Then, some variables used for in-game will be added:

```python

#speed of the ball (in pixels/second0

var ball_speed = 80
#direction of the ball (normal vector)

var direction = Vector2(-1,0)
#constant for pad speed (also in pixels/second)

const PAD_SPEED = 150

```

Finally, the process function:

```python
func _process(delta):
```

Get some useful values for computation. The first is the ball position (from the node), the second is the rectangles (Rect2) of the pads. Sprites by defaut center the textures, so a small adjustment of size/2 must be added.

```python

	var ball_pos = get_node("ball").get_pos()
	var left_rect = Rect2( get_node("left").get_pos() - pad_size/2, pad_size )
	var right_rect = Rect2( get_node("right").get_pos() - pad_size/2, pad_size )
```

Since the ball pos was obtained, integrating it should be simple:

```python
	ball_pos+=direction*ball_speed*delta
```

Then, now that the ball has a new position, it should be tested against everything. First, the floor and the roof:

```python

	if ( (ball_pos.y<0 and direction.y <0) or (ball_pos.y>screen_size.y and direction.y>0)):
		direction.y = -direction.y
```

If one of the pads was touched, change direction and increase speed a little.

```python
	if ( (left_rect.has_point(ball_pos) and direction.x < 0) or (right_rect.has_point(ball_pos) and direction.x > 0)):
		direction.x=-direction.x
		ball_speed*=1.1
		direction.y=randf()*2.0-1
		direction = direction.normalized()

```

If the ball went out of the screen, it's game over. Game restarts:

```python
	if (ball_pos.x<0 or ball_pos.x>screen_size.x):
		ball_pos=screen_size*0.5 #ball goes to screen center
		ball_speed=80
		direction=Vector2(-1,0)
```

Once everything was done with the ball, the node is updated with the new position:

```python
	get_node("ball").set_pos(ball_pos)
```

Only updating the pads according to player input. the Input class is really useful here:

```python

	#move left pad	
	var left_pos = get_node("left").get_pos()
	
	if (left_pos.y > 0 and Input.is_action_pressed("left_move_up")):
		left_pos.y+=-PAD_SPEED*delta
	if (left_pos.y < screen_size.y and Input.is_action_pressed("left_move_down")):
		left_pos.y+=PAD_SPEED*delta
		
	get_node("left").set_pos(left_pos)
		
	#move right pad	
	var right_pos = get_node("right").get_pos()
	
	if (right_pos.y > 0 and Input.is_action_pressed("right_move_up")):
		right_pos.y+=-PAD_SPEED*delta
	if (right_pos.y < screen_size.y and Input.is_action_pressed("right_move_down")):
		right_pos.y+=PAD_SPEED*delta
		
	get_node("right").set_pos(right_pos)
	
```	 


And that's it! a simple Pong was written with a few lines of code.



