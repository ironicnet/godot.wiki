# Materiales (Editando)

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

When using lightmapping (see the [Baked Light](tutorial_lightmapping) tutorial), this option determines that the lightmap should be accessed on the UV2 array instead of regular UV.

## Parameters

Some parameters also exist for controlling drawing and blending:

### Blend Mode

Objects are usually blended in Mix mode. Other blend modes (Add and Sub) exist for special cases (usually particle effects, light rays, etc) but materials can be set to them:

<p align="center"><img src="images/fixed_material_blend.png"></p>

### Line Width

When drawing lines, the size of them can be adjusted here per material.

### Depth Draw Mode

This is a tricky but very useful setting. By default, opaque objects are drawn using the depth buffer and translucent objects are not (but are sorted by depth). This behavior can be changed here. The options are:

* **Always**: Draw objects with depth always, even those with alpha. This often results in glitches like the one in the first image (which is why it's not the default).
* **Opaque Only**: Draw objects with depth only when they are opaque, and do not se depth for alpha. This is the default because it's fast, but it's not the most correct setting. Objects with transparency that self-intersect will always look wrong, specially those that mix opaque and transparent areas, like grass tree leaves, etc. Objects with transparency also can't cast shadows, this is evident i the second image.
* **Alpha Pre-Pass**: The same as above, but a depth pass is performed for the opaque areas of objects with transparency. This makes objects with transparency look much more correct. In the third image it is evident how the leaves cast shadows between them and into the floor. This setting is turned off by default because, while on PC this is not very costly, mobile devices suffer a lot when this setting is turned on, so use it with care.
* **Never**: Never use the depth buffer for this material. This is mostly useful in combination with the "On Top" flag explained above.

<p align="center"><img src="images/material_depth_draw.png"></p>

