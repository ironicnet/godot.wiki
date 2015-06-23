#Instanciamiento (Editando)

###Rationale

Tener una escena y arrojarle nodos puede funcionar en proyectos pequeños, pero a medida que los proyectos crecen, se utilizan más y más nodos y el trabajo puede volverse rápidamente inmanejable. Para resolver esto, Godot permite que los proyectos sean divididos en varias escenas. Esto, sin embargo, no funciona de igual manera en otros motores de desarrollo de juegos. De echo, es bastante diferente, motivo por el cual no deberías perderte este tutorial!

Recapitulando: Una escena es una colección de nodos organizados en una estructura de árbol, donde sólo puede haber un solo nodo actuando como raíz. 

<p align="center"><img src="images/tree.png"/></p>

En Godot, una escena puede ser creada y guardada en el disco. Pueden crearse y guardarse tantas escenas como se desee.

<p align="center"><img src="images/instancingpre.png"/></p>

Luego, mientras se está editando una escena existente o una nueva, otras escenas pueden instanciarse como parte de ésta:

<p align="center"><img src="images/instancing.png"/></p>

En figura anterior, la Escena B fue agregada a la Escena A como una instancia. Puede parecer extraño en un principio, pero al final de este tutorial tendrá mucho sentido!

###Instanciamiento, paso a paso

Para aprender cómo hacer un instanciamiento, comencemos por descargar una escena preparada para tales efectos [pre-made scene](media/instancing.zip).

Descomprime esta escena en cualquier lugar de tu preferencia. Luego, agrégala al "Project Manager" usando la opción "Import":

<p align="center"><img src="images/importproject.png"/></p>

Simplemente navega hasta dentro de la carpeta del proyecto y abre el archivo "engine.cfg". El nuevo proyecto aparecerá en la lista de proyectos. Edita el proyecto utilizando la opción "Edit".

This project contains two scenes "ball.scn" and "container.scn". The ball scene is just a ball with physics, while container scene has a nicely shaped collision, so balls can be thrown in there.

<p align="center"><img src="images/ballscene.png"></p>
<p align="center"><img src="images/contscene.png"/></p>

Open the container scene, then select the root node:

<p align="center"><img src="images/controot.png"/></p>

Afterwards, push the '+' shaped button, this is the instancing button!

<p align="center"><img src="images/continst.png"/></p>

Select the ball scene (ball.scn), the ball should appear in the origin (0,0), move it to around the center
of the scene, like this:

<p align="center"><img src="images/continstanced.png"/></p>

Press Play and Voila! 

<p align="center"><img src="images/playinst.png"/></p>

The instanced ball fell to the bottom of the pit. 

###A Little More

There can be as many instances as desired in a scene, just try instancing more balls, or duplicating them (ctrl-D or duplicate button):

<p align="center"><img src="images/instmany.png"/></p>

Then try running the scene again:

<p align="center"><img src="images/instmanyrun.png"/></p>

Cool, huh? This is how instancing works.

###Editing Instances

Select one of the many copies of the balls and go to the property editor. Let's make it bounce a lot more, so look for the bounce parameter and set it to 1.0:

<p align="center"><img src="images/instedit.png"/></p>

The next it will happen is that a green "revert" button appears. When this button is present, it means we modified a property from the instanced scene to override for a specific value in this instance. Even if that property is modified in the original scene, the custom value will always overwrite it. Pressing the revert button will restore the property to the original value that came from the scene.

###Conclusion

Instancing seems handy, but there is more to it than it meets the eye! The next part of the instancing tutorial should cover the rest..


