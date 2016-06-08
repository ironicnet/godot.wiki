### Tamaño y Anclas

Si un juego siempre corre en el mismo dispositivo y en la misma resolución, posicionar controles seria un simple tema de ajustar la posición y el tamaño de cada uno. Desafortunadamente, rara vez es el caso.

Hoy por hoy solo las televisiones tienen una resolución y relación de aspecto fijas. Todo lo demás, desde monitores de computadores a tabletas, consolas portables y teléfonos mobiles tienen diferente resolución y relación de aspecto.

Hay varios caminos para manejar esto, pero por ahora vamos simplemente a imaginar que la resolución de pantalla ha cambiado y los controles necesitan ser reposicionados. Algunos van a necesitar seguir la parte inferior de la pantalla, otros la superior, o tal vez los margenes derecho o izquierdo.

<p align="center"><img src="images/anchors.png"></p>

Esto se hace editando la propiedad *margin* de los controles. Cada control tiene cuatro margenes, izquierdo, derecho, inferior y superior. Por omisión todos representan una distancia en pixels relativa a la esquina superior derecha de el control padre o (en caso que no haya control padre) el viewport.

<p align="center"><img src="images/margin.png"></p>

Cuando los anclajes horizontales (izquierda, derecha) y/o verticales (superior, inferior) son cambiados a END, los valores de margen se vuelven relativos a la esquina inferior derecha de el control padre o el viewport.

<p align="center"><img src="images/marginend.png"></p>

Aqui el control esta configurado para expandir su esquina inferior-derecha con la del padre, por lo que al cambiar el tamaño del padre, el control siempre lo cubrirá, dejando un margen de 20 pixels:

<p align="center"><img src="images/marginaround.png"></p>

Finalmente, existe también una opción de ratio, donde 0 significa izquierda, 1 derecha y cualquier valor entre dichos valores es interpolado.

### Contenedores

Esto significa un problema difícil

Hay dos formas de hacerlo

Cajas de estilo

Ejemplo de menú de titulo

Contenedores

Temas

Foco
