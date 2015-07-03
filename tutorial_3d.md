# Creando un juego 3D

### Introducción

Desarrollar un juego 3D puede ser un reto. Esa coordenada extra, la Z, hace que muchas de las técnicas comunes que ayudaban a hacer juegos 2D simplemente ya no sirvan. Para ayudar en esta transición, vale la pena mencionar que Godot utiliza APIs muy similares para 2D y 3D. La mayoría de los nodos son iguales y están presentes tanto en 2D como 3D. De hecho, vale la pena darle un vistazo al tutorial de plataformas 3D, o los tutoriales de animación 3D de un personaje, los cuales son identicos a sus contrapartes 2D.

En 3D, los cálculos matemáticos son un poco más complejos que en 2D, así que también dale un vistazo a los [tutoriales de matemática de vectores](https://github.com/okamstudio/godot/wiki#math) en la wiki (los cuales fueron especialmente creados para desarrolladores de videojuegos, no matemáticos o ingenieros) estos tutoriales te abriran paso para desarrollar de forma eficiente juegos 3D.

### Nodo Spatial

[Node2D](class_node2d) es el nodo base para 2D. [Control](class_control) es el nodo base para toda GUI. Siguiendo este razonamiento, el engine 3D utiliza el nodo [Spatial](class_spatial) para todo lo que sea 3D.

<p align="center"><img src="images/tuto_3d1.png"></p>

Los nodos Spatial tienen una transformada local, la cual es relativa al nodo padre (siempre y cuando el nodo padre también sea o herede de tipo Spatial). Esta transformada puede ser accedida como 4x3 [Transform](class_transform), o como tres miembros [Vector3](class_vector3) los cuales representan ubicación, rotación euler (ángulos x,y,z) y escala.

<p align="center"><img src="images/tuto_3d2.png"></p>

### Contenido 3D

A diferencia del 2D, donde la carga de imágenes y el dibujado es sencillo, en 3D es un poco más dificil. El contenido necesita ser creado por una herramienta 3D especial (usualmente conocida como DCCs) y exportado a un formato de archivo de intercambio para poder ser importados en Godot (Los formatos 3D no estan estandarizados como las imágenes).

#### Modelos creados con DCC

Hay dos formas de importar modelos 3D en Godot. La primera y más común es a través del [Importador de escena 3D](import_3d), el cual permite importar escenas completas (tal cual se ven en el DCC), incluidas animaciones, rigs de esqueletos, blend shapes, etc.

La segunda forma es a través del importador de [Objeto 3D](import_meshes). Este segundo método permite imoprtar un archivo .OBJ simple como un recurso de malla, el cual puede ser puesto dentro de un nodo [Instancia de Malla](class_meshinstance) para mostrar.

#### Geometría generada

Es posible crear una geometría personalizada usando directamente el recurso [Mesh](class_mesh), basta con crear sus arrays y usar la función [Mesh.add_surface](class_mesh#add_surface). También esta disponible una clase de ayuda, [SurfaceTool](class_surfacetool), la cual proporciona una API más sencilla y ayudas para el indexado, generación de normales, tangentes, etc.

En cualquier caso, este método esta destinado a la generación de geometría estática (modelos que no se actualizarán constantemente), tal como la creación de arrays de vértices y pasarlos al API 3D tiene un costo de rendimiento significativo.

#### Geometría Inmediata

Si en cambio, es requisito generar una geometría simple que será actualizada frecuentemente, Godot provee un nodo especial, [ImmediateGeometry](class_immediategeometry), el cual provee una API OpenGL 1.x de modo inmediato para crear puntos, líneas, triangulos, etc.

#### 2D in 3D

Mientras Godot posee un potente motor 2D, muchos tipos de juegos utilizan 2D en un entorno 3D. Mediante el uso de una cámara fija sin rotación (sea ortogonal o en perspectiva), nodos como [Sprite3D](class_sprite3d) y [AnimatedSprite3D](class_animatedsprite3d) pueden ser usados para crear juegos 2D con la ventaja de mezclarlos con fondos 3D, parallax más realista, efectos de iluminación y sombras, etc.

La desventaja, por supuesto, es que agrega complejidad y reduce el rendimiento en comparación al 2D plano, como así también la falta de referencia de trabajar en pixeles.

### Entorno

Además de editar una escena, es frecuentemente común editar el entorno. Godot provee el nodo [WorldEnvironment](class_worldenvironment) el cual permite cambiar el color de fondo, el modo (poner un skybox), y la aplicación de varios tipos de efectos de post procesamiento incluidos. Los entornos pueden ser sobreescritos en la cámara.

### 3D Viewport

Editing 3D scenes is done in the 3D tab. This tab can be selected manually, but it will be automatically enabled when a Spatial node is selected.

<p align="center"><img src="images/tuto_3d3.png"></p>

Default 3D scene navigation controls are similar to Blender (aiming to have some sort of consistency in the free software pipeline..), but options are included to customize mouse buttons and behavior to be similar to other tools in Editor Settings:

<p align="center"><img src="images/tuto_3d4.png"></p>

#### Coordinate System

Godot uses the [metric](http://en.wikipedia.org/wiki/Metric_system) system for everything. 3D Physics and other areas are tuned for this, so attempting to use a different scale is usually a bad idea (unless you know what you are doing).

When working with 3D assets, it's always best to work in the correct scale (set your DCC to metric). Godot allows scaling post-import and, while this works in most cases, in rare situations it may introduce floating point precision issues (and thus, glitches or artifacts) in delicate areas such as rendering or physics. So, make sure your artists always work in the right scale!

The Y coordinate is used for "up", though for most objects that need alignment (like lights, cameras, capsule collider, vehicle, etc), the Z axis is used as a "pointing towards" direction. This convention roughly means that:

* **X** is sides
* **Y** is up/down
* **Z** is front/back

#### Space and Manipulation Gizmos

Moving objects in the 3D view is done through the manipulator gizmos. Each axis is represented by a color: Red, Green, Blue represent X,Y,Z respectively. This convention applies to the grid and other gizmos too (and also to the shader language, ordering of components for Vector3,Color,etc).

<p align="center"><img src="images/tuto_3d5.png"></p>

Some useful keybindings:
* To snap motion or rotation, press the "s" key while moving, scaling or rotating.
* To center the view on the selected object, press the "f" key.

#### View Menu

The view options are controlled by the `[view]` menu. Pay attention to this little menu inside the window because it is often overlooked!

<p align="center"><img src="images/tuto_3d6.png"></p>

#### Default Lighting

The 3D View has by some default options on lighting:

* There is a directional light that makes objects visible while editing turned on by default. It is no longer visible when running the game.
* There is subtle default environment light to avoid places not reached by the light to remain visible. It is also no longer visible when running the game (and when the default light is turned off).

These can be turned off by toggling the "Default Light" option:

<p align="center"><img src="images/tuto_3d8.png"></p>

Customizing this (and other default view options) is also possible via the settings menu:

<p align="center"><img src="images/tuto_3d7.png"></p>

which opens this window, allowing to customize ambient light color and default light direction:

<p align="center"><img src="images/tuto_3d9.png"></p>

#### Cameras

No matter how many objects are placed in 3D space, nothing will be displayed unless a [Camera](class_camera) is also added to the scene. Cameras can either work in orthogonal or perspective projections:

<p align="center"><img src="images/tuto_3d10.png"></p>

Cameras are associated and only display to a parent or grand-parent viewport. Since the root of the scene tree is a viewport, cameras will display on it by default, but if sub-viewports (either as render target or picture-in-picture) are desired, they need their own children cameras to display.

<p align="center"><img src="images/tuto_3d11.png"></p>

When dealing with multiple cameras, the following rules are followed for each viewport:

* If no cameras are present in the scene tree, the first one that enters it will become the active camera. Further cameras entering the scene will be ignored (unless they are set as _current_).
* If a camera has the "_current_" property set, it will be used regardless of any other camera in the scene. If the property is set, it will become active, replacing the previous camera.
* If an active camera leaves the scene tree, the first camera in tree-order will take it's place.

#### Lights

There is no limitation on the number of lights and types in Godot. As many as desired can be added (as long as performance allows). Shadow maps are, however, limited. The more they are used, the less the quality overall.

It is possible to [bake lighting](tutorial_light_baking), to avoid using large amount of real-time lights and improve performance.