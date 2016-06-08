# Coordenadas de mouse y entrada

## Acerca

El motivo de este pequeño tutorial es aclarar varios errores comunes sobre las coordenadas de entrada.

## Coordenadas de Hardware de Visualización

Usar coordenadas de hardware tiene sentido en caso de escribir UIs pensadas para correr en PC, como editores, MMOs, herramientas, etc. No tiene mucho sentido fuera de dichos usos.

La única forma de confiable de obtener dicha información es usando funciones como:

```python
OS.get_video_mode_size()
Input.get_mouse_pos()
```

De todas formas, esto es desalentado prácticamente en cualquier situación. Por favor no use estas funciones a no ser que realmente sepa lo que hace.

## Coordenadas de Visualización de Viewport

Godot utiliza viewports para visualizar contenido, los cuales pueden tener cambios de escala mediante varias opciones (ve el tutorial [Multiple Screen Resolutions](tutorial_multires)). Usa, entonces, las funciones en los nodos para obtener las coordenadas de mouse y tamaño del viewport, por ejemplo:

```python

func _input(ev):
   # Mouse in viewport coordinates

   if (ev.type==InputEvent.MOUSE_BUTTON):
       print("Mouse Click/Unclick at: ",ev.pos)
   elif (ev.type==InputEvent.MOUSE_MOTION):
       print("Mouse Motion at: ",ev.pos)

   # Print the size of the viewport

   print("Viewport Resolution is: ",get_viewport_rect().size)

func _ready():
   set_process_input(true)