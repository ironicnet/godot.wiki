# Recursos

### Nodos y Recursos

Hasta aquí, [Node](class_node) ha sido el mas importante tipo de dato en Godot, como la mayoría de los comportamientos y características del motor son implementados a través de ellos. hay, sin embargo, otros tipo de dato que es igualmente de importante. Este es [Resource](class_resource).

Si bien los *Nodos* se enfocan en comportamientos, como dibujar un Sprite, dibujar un modelo 3D, las físicas, Controles de GUI, etc, los *Recursos* son meros *contenedores de datos*. Esto quiere decir que ellos no hacen ninguna acción ni procesan ninguna información. Los Recursos solo contienen datos.

Ejemplos de recursos son [Texture](class_texture), [Script](class_script), [Mesh](class_mesh), [Animation](class_animation), [Sample](class_sample), [AudioStream](class_audiostream), [Font](class_font), [Translation](class_translation), etc. 

Cuando Godot graba o carga (desde disco) una escena (.scn or .xml), una imagen (png, jpg), un script (.gd) o casi cualquier cosa, tal archivo es considerado un recurso.

Cuando un recurso es cargado desde disco, **es siempre cargado una vez**. Es decir, si hay una copia de ese recurso ya cargado en memoria, intenta cargar el recurso de nuevo y acaba devolviendo la misma copia una y otra vez. Esto corresponde con el acto que los recursos son solo contenedores de datos, entonces no hay necesidad de tenerlos duplicados.

Típicamente, todo objeto en Godot (Node, Recurso, o algo más) puede exportar propiedades, las propiedades pueden ser de mucho tipos (como un string, entero, Vector2, etc) y uno de esos tipos puede ser un recurso. Es decir, que ambos, nodos y recursos pueden contener recursos como propiedades. Para hacer esto un poco más visual:

<p align="center"><img src="images/nodes_resources.png"></p>

### Externo vs Empotrado

Propiedades de Recurso, puede hacer referencia a los recursos de dos maneras, *externo* (en disco) o "empotrados". Para ser mas especifico, aquí está un [Texture](class_texture) en un nodo [Sprite](class_sprite):

<p align="center"><img src="images/spriteprop.png"></p>

Presionando el botón ">" al lado derecho de la vista previa, permite ver y editar las propiedades de los recursos. Una de las propiedades (path) muestra desde donde vino. En este caso, vino desde una imagen png.

<p align="center"><img src="images/resourcerobi.png"></p>

Cuando el recurso viene desde un archivo, este es considerado un recurso *externo*. Si la propiedad path es borrada (o si no tenía una ruta inicialmente), este es considerado un recurso "empotrado".

Por ejemplo si la ruta `"res://robi.png"` es borrado desde la propiedad "path" como en el ejemplo anterior, y luego la escena es grabada, el recurso sera grabado dentro del archivo de escena .scn, no hará más referencia al "robi.png" externo. Sin embargo, incluso si es guardado como empotrado, y la escena es instanciada varias veces, el recurso siempre será cargado una sola vez. Es decir, las diferentes escenas del Robot Robi instancidas a la vez, seguirán compartiendo la misma imagen.


### Cargando recursos desde código

Cargar recursos desde código es fácil, hay dos formas de hacerlo. La primera es usar load(), como esto:

```python

func _ready():

        var res = load("res://robi.png") # el recurso es cargado cuando se ejecuta la línea
        get_node("sprite").set_texture(res)
```

La segunda forma es más óptima, pero solo trabaja con un parámetro string fijo, porque este carga el recurso en tiempo de compilación.

```python

func _ready():

        var res = preload("res://robi.png") # recurso es cargado al compilar
        get_node("sprite").set_texture(res)
```

### Cargando Escenas

Las escenas también son recursos, pero hay una excepción. Las escenas con guardadas en disco son recursos de tipo [PackedScene](class_packedscene), es decir que, la escena es empaquetada dentro de un recurso.

Para obtener una unstancia de la escena, el método [instance](class_packedscene#instance)() debe ser usado.

```python
func _on_shoot():

        var bullet = preload("res://bullet.scn").instance()
        add_child(bullet)                  
```

Este método crea un nodo en la jerarquía, lo configura (define todas las propiedades) y retorna el nodo raiz de la escena, que puede ser agregado a cualquier otro nodo.

La manera tiene muchas ventajas, Como la función [instance](class_packedscene#instance)() es tan rápida, agragar un contenido extra a la escena puede hacerse eficientemente. Nuevo enemigos, balas, efectos, etc., pueden ser agregados o removidos rápidamente, sin tener que cargarlos de nuevo desde el disco cada vez. Es importante recordar que, como siempre las, imágenes, meshes, etc, son todos compartidos entre las instancias de escenas.

### Liberando Recursos

Los recurso se extienden de [Reference](class_reference). Por lo tanto, cuando un recurso no esta más en uso, él automáticamente se liberará a sí mismo, ya que, en mucho casos, los recursos están contenidos en nodos, script u otros recursos, cuando un nodo es removido o liberado, todos los recursos hijos también son liberados.


### Scripting

Como cualquier objeto en Godot, no solo nodos, los recursos pueden también ser definidos por medio de código, Pero generalmente no hay mucha ganancia, ya qué los recursos solo son contenedores de datos.