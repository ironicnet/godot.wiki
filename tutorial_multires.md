# Escalado de Pantalla y Múltiples Resoluciones

### Resolución Base

Una resolución de pantalla base para el proyecto puede ser especificado en la configuración del proyecto.

<p align="center"><img src="images/screenres.png"></p>

Sin embargo, Lo que hace no es tan obvio, Cuando se ejecuta en un PC, el motor intentara configurar esta resolución (o usar alguna más pequeña si falla). En un mobile, consolas o dispositivo con una resolución fija o renderizado a pantalla completa, la resolución será ignorada y la resolución nativa será usada. para compensar esto, Godot ofrece muchas formas para controlar como la pantalla se cambiará de tamaño y estirará para diferentes tamaños de pantalla.

### Cambiar Tamaño

hay muchos tipos de dispositivos, con muchos tipos de pantalla, que a su ves tienen diferente densidad de pixel y resoluciones. Manejar todos ellos puede llevar mucho trabajo, así que Godot intenta hacer la desarrollador la vida un poco más fácil. El nodo [Viewport](class_viewport) tiene muchos funciones para manejar el cambio de tamaño, y el nodo raíz del árbol de la escena es siempre un viewport (las escenas cargadas son instanciadas como hijas de esta, y puede siempre se accedida llamando a `get_tree().get_root()` o `get_node("/root")`).

En todo caso, cambia los parámetros del Viewport raíz es probablemente la forma más flexible para lidiar con el problema, pero puede llevar mucho trabajo, código y prueba, por ello que Godot provee un conjunto simples de parámetros en la configuración del proyecto para manejar múltiples resoluciones.

### Configuraciones de Estirar

Las configuraciones de estirar están ubicadas en la configuración del proyecto, es solo un grupo de variables de configuración que provee muchas opciones:

<p align="center"><img src="images/stretchsettings.png"></p>

#### Modo Estirar

* **Disabled**: El primero del modo estirar. Por defecto está desactivado, es decir, el estiramiento no sucede (cuanto más grande es la pantalla o ventana, cuanto más grande sea la resolución, siempre calza con 1:1 pixeles).
* **2D**: En este modo, la resolución está especificada en display/width y display/heigh en la configuración del proyecto. Será estirada para cubrir toda la pantalla, es decir, que 3D no será afectada (solo renderizará a alta resolución) y en 2D, además, será renderizado a alta resolución, y simplemente ampliada.
* **Viewport**: El escalado Viewport es distinto, el [Viewport](class_viewport) raíz es configurado como objetivo del render, y renderiza precisamente a la resolución especificada en la sección `display/` de la configuración del proyecto. Finalmente, este viewport es copiado y escalado para ajustarse a la pantalla. Este modo es útil cuando trabajas juegos con píxeles precisos, o solo por causa de renderizar a baja resolución para mejorar el rendimiento. 

<p align="center"><img src="images/stretch.png"></p>

#### Aspecto de Estirar

* **Ignore**: ignora la proporción de aspecto cuando se estira la pantalla. Esto significa que la resolución original se estirará para adaptarse a la nueva, incluso si es más ancho o más estrecho.
* **Keep**: mantiene  la proporción de aspecto cuando se estira la pantalla. es decir, que la resolución original será mantenida cuando se encaje a la nueva, y barras negras serán agregadas al los costados o arriba y abajo de la pantalla.
* **Keep Width**: Mantiene la  proporción de aspecto cuando se estira la pantalla. pero si la pantalla resultante es más grande que la resolución especificada, será estirada verticalmente (y será reportado más resolución vertical en el viewport, proporcionalmente). Esta es usualmente la mejor opción para crear GUIs o HUDs que escalan, así algunos controles pueden ser anclados a la parte de abajo ([ver Tutorial](tutorial_gui_repositioning)).
* **Keep Height**: Mantiene la  proporción de aspecto cuando se estira la pantalla. pero si la pantalla resultante es más ancha que la resolución especificada, será estirada horizontalmente (y será reportado más resolución horizontal en el viewport, proporcionalmente). Esta es usualmente la mejor opción para juegos 2D que avanzan horizontalmente (como corredores o plataformas).