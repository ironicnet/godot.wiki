# Pantalla de presentación

### Tutorial

Este será un simple tutorial para cementar la idea básica de como el subsistema GUI trabaja. La meta será crear una realmente simple, estática, pantalla de presentación.

Lo siguiente es un archivo con los assets que seran usados:

[robisplash_assets.zip](media/robisplash_assets.zip)


### Configuración

Crea una escena con una resolución de pantalla de 800x450, y que se vea como esta:

<p align="center"><img src="images/robisplashscene.png"></p>
<p align="center"><img src="images/robisplashpreview.png"></p>

El nodo "background" y "logo" son del tipo [TextureFrame](class_textureframe). Estos tienen una propiedad especial para configurar la textura a ser mostrada, solo carga el archivo correspondiente.

<p align="center"><img src="images/texframe.png"></p>

El nodo "start" es un [TextureButton](class_texturebutton), toma varias imágenes para diferentes estados, pero solo el "normal" y "pressed" serán usados en este ejemplo:

<p align="center"><img src="images/texbutton.png"></p>

Finalmente, el nodo "copyright" es un [Label](class_label). Los Label se les puede asignar una fuente personalizada editando la siguiente propiedad:

<p align="center"><img src="images/label.png"></p>

Como nota al margen, la fuente fue importada desde un TTF, hay un [tutorial especifico](import_fonts) para fuentes.