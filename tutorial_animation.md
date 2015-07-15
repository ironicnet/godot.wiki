# Tutorial de Animación 

### Introducción

Este tutorial explicará como todo es animado en Godot. El sistema de animación de Godot es extremadamente poderoso y flexible. 

Para iniciar, vamos a simplemente usar la escena del anterior tutorial (Pantalla de presentación). La meta será agregar una simple animación a esta. Aquí esta la copia por si acaso: [robisplash.zip](media/robisplash.zip)


### Creando la Animación

Primero que todo, agrega un nodo [AnimationPlayer](class_animationplayer) a la escena, hazla un hijo de "bg" (el nodo raíz):

<p align="center"><img src="images/animplayer.png"></p>

Cuando un nodo de este tipo es seleccionado, el panel editor de animación aparecerá:

<p align="center"><img src="images/animpanel.png"></p>

Entonces, Es momento de crear una nueva animación!. Presiona el botón nueva animación y nombre la animación como "intro".

<p align="center"><img src="images/animnew.png"></p>

Después de que la animación  ha sido creada, entonces es momento de editarla, presionando el botón "edit":

<p align="center"><img src="images/animedit.png"></p>

### Editando la Animación

Ahora es cuando la magia aparece!. Muchas cosas pasan cuando el botón "edit" es presionado, lo primero es que el editor de animación aparece arriba del panel de animación.


<p align="center"><img src="images/animeditor.png"></p>

Pero lo segundo, y mas importante, es que el editor de propiedades entra en el modo "editando animación". En este modo, un icono de llave aparece al lado de cada propiedad en el editor de propiedades. Esto permite que, en Godot, *cualquier propiedad de un objeto* pueda ser animado:

<p align="center"><img src="images/propertykeys.png"></p>


### haciendo que el Logo aparezca

Lo siguiente, el logo aparece desde arriba de la pantalla. luego seleccionando el "animation player", el panel editor se quedará visible hasta que manualmente se esconda (o el nodo de animación sea borrado). Tomando la ventaja de esto, selecciona el nodo "logo" y ve a la propiedad "Pos", Muevelo hacia arriba, a la posicion 114, -400. una vez en esta posición, presiona el botón de la llave junto a la propiedad:

<p align="center"><img src="images/keypress.png"></p>

Como el rastro es nuevo, un dialogo aparecerá preguntando para crearlo. Confírmalo!

<p align="center"><img src="images/addtrack.png?nolink |}

Y el keyframe será agregado en el editor de "animation player":

<p align="center"><img src="images/keyadded.png"></p>

Segundo, mueve el cursor del editor al final, cliqueando aquí:

<p align="center"><img src="images/move_cursor.png"></p>

Cambia la posicion del logo a 114,0 y un click en keyframe denuevo. con dos keyframes, la animación sucede. 

<p align="center"><img src="images/animation.png"></p>

Presionando Play en el panel de animación hará que el logo descienda. Para probar esto ejecutando la escena, el botón autoplay puede tirar la animación automáticamente al inicio cuando la escena comience:

<p align="center"><img src="images/autoplay.png"></p>

Y finalmente, cuando corra la escena, la animación debería verse como esto:

<p align="center"><img src="images/out.gif"></p>

