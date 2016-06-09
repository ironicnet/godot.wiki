# Instanciamiento (continuación) (Editando)

###Recapitulación

Las Instancias tiene muchos usos prácticos. Echa un vistazo, al instanciar tienes:

* La habilidad para subdividir las escenas y hacerlas fácil de administrar.
* Una mayor alternativa flexible para prefabricados (y mucho más poderoso dado que las instancias trabajan a muchos niveles).
* Una forma de diseño del flujo del juego más compleja o incluso UIs (Los elementos UI también son nodos en Godot).

###Lenguaje de Diseño

Pero el punto fuerte real de las instancias de escena es que trabajan como un excelente lenguaje de diseño.
Este es más o menos lo que hace a Godot especial y diferente a cualquier otro motor que hay. Todo el motor fue diseñado desde cero en torno a este concepto.

Cuando haces juegos con Godot, el enfoque recomendado es dejar de lado otros patrones de diseño como MVC o diagramas de Relacion-Entidad y comenzar a pensar en los juegos de una forma más natural. Empieza por imaginar los elementos visibles en un juego, los que pueden ser nombrados no solo por un programador sino por cualquiera.

Por ejemplo, Así es como un simple juego de disparos puede ser imaginado:

<p align="center"><img src="images/shooter_instancing.png"/></p>

Es bastante fácil llegar a un diagrama como este para casi cualquier tipo de juego. Solo describe los elementos que vengan a la mente y luego las flechas que representan la pertenencia.

Luego de que este diagrama existe, hacer un juego estará basado en crear una escena para cada uno de esos nodos, y usar instancias (ya sea por código -más de eso después- o desde el editor) para representar la pertenencia.

Mucho del tiempo invertido en programar juegos (o software en general) es usado en diseñar una arquitectura y montando componentes del juego a la arquitectura. El diseño basado en escenas remplaza eso y hace el desarrollo mucho más rápido y sencillo, permitiendo concentrarse en el juego en sí. Un diseño basado en Escenas/Instanciación es extremadamente eficiente en el ahorro de una gran parte del trabajo, ya que la mayoría de los componentes diseñados hacen referencia directamente a la escena. De esta forma, nada o poco código estructurado es necesario.

Lo siguiente es un ejemplo mas complejo, un tipo de juego de mundo abierto con un montón de assets y partes que interactúan:

<p align="center"><img src="images/openworld_instancing.png"/></p>

Hace algunos cuartos con muebles, entonces conéctalos. Haz una casa después, y usa esos cuartos en su interior. La casa puede ser parte de una ciudadela, que tiene muchas casas. Finalmente la ciudadela puede ser puesta en el mapa del terreno del mundo. Agrega también guardias y otros NPCs al la ciudadela, previamente creados en su escena.

Con Godot, los juegos pueden crecer rápidamente como decidas, ya que sólo más escenas tienen que ser hechas e instanciadas. El editor UI está también diseñado para ser operado por no programadores también, ya que el proceso usual de un equipo de desarrollo contempla artistas 3D o 2D, diseñadores de niveles, diseñadores de juego, animadores, etc, todos trabajando con la interfaz del editor.


###Sobrecarga de información!
No te preocupes mucho, la parte importante de este tutorial es crear conciencia de como las escenas e instancias son usadas en la vida real. La mejor forma de entender todo esto es hacer algunos juegos.

Todo será muy obvio cuando lo pongas en practica, entonces, por favor no te rasques la cabeza y ve al siguiente tutorial!

