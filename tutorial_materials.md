# Materiales

## Introducción

Los materiales pueden ser aplicados a casi todos los objetos 3D. Un material define como la luz reacciona sobre un objeto. Hay muchos tipos de materiales, pero los principales son [FixedMaterial](class_fixedmaterial) y [ShaderMaterial](class_shadermaterial). Existen tutoriales para cada uno de ellos [aquí (FixedMaterial)](tutorial_fixed_materials) y [aquí (ShaderMaterial)](tutorial_shader_materials). 
Este tutorial es sobre las propiedades básicas comunes entre ellos.

<p align="center"><img src="images/material_flags.png"></p>

## Flags

Sin importar de que tipo sean los materiales, hay un conjunto de flags asociadas. Cada una tiene diferente uso y se explican a continuación.

### Visible

Conmuta la visibilidad o no de un objeto. Si no esta tildada el objeto no se vera.

### Double Sided & Invert Faces (Doble faz y caras invertidas)

Por defecto, Godot solo muestra caras geométricas (triángulos) cuando la cámara los apunta. Para hacer esto dichas caras deben ser vistas en sentido de las agujas del reloj. Esto ahorra mucho procesamiento de GPU ya que los triángulos no visibles no se dibujarán. Sin embargo, se puede necesitar que algunos objetos planos sean dibujados siempre y para esto existe la flag “Doubled Sided” que asegura que sin importar desde donde se apunte, siempre se dibuje.
También es posible invertir este chequeo y dibujar caras que miran en contra del sentido de las agujas del reloj, lo cual no es muy útil salvo algunos casos como el dibujado de contornos.

### Unshaded (Sin sombra)

Los objetos son siempre oscuros a menos que una luz incida sobre ellos, y los cambios en su sombreado dependerán del tipo y la dirección de las luces. Cuando esta flag este tildada en vez de ver un color difuso, se mostrará la textura tal como es, sin sombras:

<p align="center"><img src="images/material_unshaded.png"></p>

### On Top (Encima de todo)

Cuando este flag este activado, el objeto se dibujara una vez dibujado los demás objetos y sin evaluar profundidad. Esto suele ser útil solo para HUD (Interfaces durante el juego) o artilugios.

### Ligthmap on UV2

Cuando se usa Lightmapping (Ver el tutorial [Baked Light](tutorial_lightmapping)), esta opción determina que debería ser accesado el lightmap en el array UV2 en lugar del UV regular.

## Parámetros

Existen también algunos parámetros para controlar el dibujado y la mezcla:

### Blend Mode (Modo de mezcla)

Los objetos son generalmente mezclados en "Mix mode". Otros modos de mezcla (Add y Sub) existen para casos especiales (generalmente efectos de partículas, rayos de luz, etc) pero deben definirse materiales para esto:

<p align="center"><img src="images/fixed_material_blend.png"></p>

### Line Width (Ancho de línea)

Cuando se dibujan líneas, el tamaño de estas puede ser ajustado aquí para cada material.

### Depth Draw Mode (Modo de dibujado de profundidad)

Este es un ajuste tramposo pero muy útil. Por defecto, los objetos opacos son dibujados usando el buffer de profundidad y los objetos traslucidos no (pero son ordenados según profundidad). Este comportamiento se puede cambiar aquí. Las opciones son:

* **Always (Siempre)**: Dibujar siempre objetos con profundidad, incluso aquellos con alfa. Esto suele producir glitches (errores leves) como se muestra en la primer imagen de aquí abajo (por lo cual esta opción no es la predeterminada).
* **Opaque Only (Solo opacos)**: Dibujar objetos con profundidad solo cuando estos son opacos, y sin profundidad para traslucidos. Este modo es el predeterminado porque es el más rápido, pero no el más correcto. Objetos con transparencia que intersecten consigo mismo siempre tendrán una apariencia errónea, especialmente si combinan áreas traslucidas y opacas, como las hojas de un árbol, etc. Los objetos con transparencias tampoco pueden proyectar sombras, esto es evidente en la segunda imágen de aquí abajo.
* **Alpha Pre-Pass (pasada previa de alfa)**: Al igual que el anterior, pero se realiza un análisis de profundidad para las áreas opacas de los objetos con transparencia. Esto hace que los objetos con transparencia luzcan de una forma mucho más correcta. En la tercer imágen es evidente como las hojas arrojan sombras entre ellas y en el piso. Este ajuste esta desactivado por defecto ya que, mientras en PC este proceso no supone gran peso,para dispositivos móviles implica un gran impacto sobre su rendimiento, por tal motivo se debe usar cuidadosamente.
* **Never (Nunca)**: Nunca usar el buffer de profundidad para este material. Esto suele ser más util cuando se combina con el flag "On Top" explicado anteriormente.

<p align="center"><img src="images/material_depth_draw.png"></p>

