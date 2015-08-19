# Viewports (Visores)

###Introducción

Godot posee una pequeña pero muy útil característica llamada viewports. Los Viewports son, como su nombre lo indica, rectangulos donde el mundo es dibujado. Estos tienen tres usos principales, pero pueden ser adaptados con flexibilidad para muchos más. Todo esto puede ser realizado mediante el nodo [Viewport](class_viewport).

<p align="center"><img src="images/viewportnode.png"></p>

Los usos principales en cuestión son:

* **Scene Root**: El root (la raíz o nodo principal) de una escena activa es siempre un Viewport. Este será el que mostrará las escenas creadas por el usuario. (Deberías saber esto si has leído los tutoriales anteriores!)
* **Sub-Viewports**: Estos pueden ser creados cuando un Viewport es hijo de un [Control](class_control).
* **Render Targets**: Los Viewports pueden ser configurados en modo "Render Target". Esto significa que el viewport no es directamente visible, pero su contenido puede ser accedido mediante una [Textura](class_texture).

###Input()

Viewports también son responsables de distribuir eventos de entrada de forma ajustada y escalada apropiadamente a todos sus nodos hijos. Tanto el viewport principal (root) y los sub-viewports hacen esto de forma automática, pero no así los render targets. Por tal motivo, de ser necesario, el usuario debe hacer esto de forma manual mediante la función [Viewport.input](class_viewport#input).

###Listener 

Godot soporta sonido 3D (Tanto en nodos 2D como 3D), más de esto en otro tutorial (algún día). Para que este tipo de sonido sea audible, el viewport necesita estar habilitado como listener (para 2D o 3D). Si estas usando un un viewport personalizado para mostrar tu mundo, no olvides habilitar esto!

### Cámaras (2D & 3D)

Cuando se usa una [Cámara 3D](class_camera) ó [Cámara 2D](class_camera2d), las cámaras siempre se mostrarán en el viewport padre más cercano (en dirección al root o principal). La siguiente jerarquía servirá como ejemplo:

- Viewport
  - Camera

La cámara se mostrará en el viewport padre, pero en el siguiente:

- Camera
  - Viewport

No lo hará (o podría mostrarse en el viewport raíz si es una sub-escena).

Puede haber solo una cámara activa por viewport, por lo que si hay más de una, asegúrese que la desea, realmente tiene activada la propiedad "current", o haga la cámara activa llamando a:

```python
camera.make_current()
```
### Escalar y Estirar

Los Viewports tienen una propiedad "rect". X e Y no son usados a menudo (solo el viewport raíz realmente los usa), Mientras Width y Height representan el tamaño del viewport en pixeles. Para los Sub-Viewports, esos valores están sobrescritos por el control de los padres, pero para los objetivos de dibujado este configura su resolución.

Es también posible escalar el contenido 2D y hacerlo creer que la resolución del viewport es otra, que, la especificada en el rect, llamando a: 

```python
viewport.set_size_override(w,h) #tamaño personalizado para 2D
viewport.set_size_override_stretch(true/false) #activa estirar para tamaño personalizado
```

El viewport raíz usa esto para las opciones de estirar en la configuración del proyecto.

### Mundos

Para 3D, un Viewport contendrá un [World](class_world). Este es básicamente, el universo que enlaza la física y el renderizado.  los nodos Spatial-base registrarán usando el el Mundo de los viewport mas cercanos. Por defecto, los viewports recientemente creados no contienen un mundo pero usan el mismo como un viewport padre (el viewport raíz contiene uno aunque, es uno de los objetos que son renderizados por defecto). Un mundo puede ser configurado en un viewport usando la propiedad "world", y eso separará todos los nodos hijos de ese viewport desde interactuar con el viewport mundo padre. Esto es especialmente útil en escenarios donde, por ejemplo, tu podrías querer mostrar un caracter por separado en un juego establecido en 3D (como en Starcraft).

Como una ayuda para situaciones donde tu quieras crear viewports que muestren un solo objeto y no quieras crear un mundo, el viewport tiene una opción para usar su propio mundo. Esto es muy útil cuando tu quieres instanciar un caracter 3D u objetos, en un mundo 2D.

Para 2D, cada viewport siempre contiene su propio mundo [World2D](class_world2d). Esto es suficiente en mucho de los casos, pero en caso de compartirlos podría ser decisivo, es posible hacer así una llamada a la API viewport manualmente.

### Captura

Es posible consultar una captura del contenido del viewport, Para el viewport raíz esto es efectivamente una captura de pantalla. Esto es echo con la siguiente API:

```python
# encola una captura de pantalla, no sucede inmediatamente
viewport.queue_screen_capture() 
```

Después un frame o dos (revisa _process()), la captura estará lista,  recupérala usando:
```python
var capture = viewport.get_screen_capture()
```
Si la imagen retornada está vacía, la captura aun no sucede, espera un poco mas, ya qué esta API es asíncrona.

### Sub-Viewport

Si el viewport es un hijo de un control, se activará y mostrará cualquier cosa que tenga. El diseño es algo como esto:

-  Control
   -  Viewport

El viewport cubrirá el área de su control padre completamente.

<p align="center"><img src="images/subviewport.png"></p>


### Render Target

Para configurar un render target, solo cambia la propiedad "render target" del viewport activado. Nota que lo que sea que este dentro no será visible en el editor de escena. Para mostrar el contenido, debes usar la textura del render target. Esto puede ser pedido por medio de código (por ejemplo): 

```python
var rtt = viewport.get_render_target_texture() 
sprite.set_texture(rtt)
```
Por defecto, el re-renderizado del render target sucede cuando el la textura de este ha sido dibujada en un frame. Si es visible, será renderizada, de otra manera no. Este comportamiento puede ser cambiado a renderizado manual (una vez), o siempre renderizar, si importar si es visible o no.

unas pocas clases son creadas para hacer esto mas fácil en muchos de los casos mas comunes dentro del editor: 

* [ViewportSprite](class_viewportsprite) (para 2D).
* [ViewportQuad](class_viewportquad) (para 3D).
* [ViewportFrame](class_viewportframe) (para GUI).

Asegurate de hecharle un vistazo a los demos de viewport! (carpeta viewport en demo.zip disponible para la descarga, ó [aquí](https://github.com/okamstudio/godot/tree/master/demos/viewport).
