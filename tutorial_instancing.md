#Instanciamiento (Editando)

###Fundamento

Tener una escena y arrojarle nodos puede funcionar en proyectos pequeños, pero a medida que los proyectos crecen, se utilizan más y más nodos y el trabajo puede volverse rápidamente inmanejable. Para resolver esto, Godot permite que los proyectos sean divididos en varias escenas. Esto, sin embargo, no funciona de igual manera en otros motores de desarrollo de juegos. De hecho, es bastante diferente, ¡motivo por el cual no deberías perderte este tutorial!

Recapitulando: Una escena es una colección de nodos organizados en una estructura de árbol, donde sólo puede haber un solo nodo actuando como raíz. 

<p align="center"><img src="images/tree.png"/></p>

En Godot, una escena puede ser creada y guardada en el disco. Pueden crearse y guardarse tantas escenas como se desee.

<p align="center"><img src="images/instancingpre.png"/></p>

Luego, mientras se está editando una escena existente o una nueva, otras escenas pueden instanciarse como parte de ésta:

<p align="center"><img src="images/instancing.png"/></p>

En la figura anterior, la Escena B fue agregada a la Escena A como una instancia. Puede parecer extraño en un principio, ¡pero al final de este tutorial tendrá mucho sentido!

###Instanciamiento, paso a paso

Para aprender cómo hacer un instanciamiento, comencemos por descargar una [escena preparada](media/instancing.zip) para tales efectos.

Descomprime esta escena en cualquier lugar de tu preferencia. Luego, agrégala al "Project Manager" usando la opción "Import":

<p align="center"><img src="images/importproject.png"/></p>

Simplemente navega hasta dentro de la carpeta del proyecto y abre el archivo "engine.cfg". El nuevo proyecto aparecerá en la lista de proyectos. Edita el proyecto utilizando la opción "Edit".

Este proyecto contiene dos escenas "ball.scn" y "container.scn". La escena de la pelota consiste simplemente en una pelota con propiedades físicas ("physics"), mientras que la escena contenedora tiene una colisión apropiadamente establecida, de modo que las pelotas puedan ser arrojadas a la misma.

<p align="center"><img src="images/ballscene.png"></p>
<p align="center"><img src="images/contscene.png"/></p>

Abre la escena "container", y luego selecciona el nodo raíz:

<p align="center"><img src="images/controot.png"/></p>

A continuación, presiona el botón con el símbolo "+". ¡Este es el botón de instanciación!

<p align="center"><img src="images/continst.png"/></p>

Selecciona la escena de la pelota (ball.scn). La pelota debería aparecer en el origen de coordenadas (0,0). Muévela hacia el centro de la escena, así:

<p align="center"><img src="images/continstanced.png"/></p>

Presiona "Play" y ¡Voila!

<p align="center"><img src="images/playinst.png"/></p>

La pelota instanciada cayó al fondo del pozo. 

###Un poco más

Pueden haber tantas instancias en una escena como se desee. Sólo intenta instanciar más pelotas o duplicarlas (presionando "Ctrl + D" o el botón "Duplicate"):

<p align="center"><img src="images/instmany.png"/></p>

Luego intenta correr la escena otra vez:

<p align="center"><img src="images/instmanyrun.png"/></p>

Está bueno, ¿no? Así es como funciona el instanciamiento.

###Editando instancias

Selecciona una de las muchas copias de la pelota y ve al editor de propiedades ("Property Editor"). Hagamos que rebote mucho más, buscando el parámetro "Bounce" y estableciéndolo a "1.0":

<p align="center"><img src="images/instedit.png"/></p>

Lo próximo que sucederá es que aparecerá un botón verde con la etiqueta "Revert". Cuando este botón está presente, significa que hemos modificado una propiedad en la escena instanciada, ignorando su valor original. Aún cuando esa propiedad es modificada en la escena original, el valor establecido siempre prevalecerá por sobre el de la escena original. Al presionar el botón "Revert" se reestablecerá la propiedad a su valor por defecto, proveniente de la escena original.

###Conclusión

El instanciamiento resulta provechoso, ¡pero hay más en esto de lo que se ve a simple vista! La próxima parte del tutorial de instanciamiento debería cubrir el resto.


<br>
[Anterior](https://github.com/ironicnet/godot/wiki/tutorial_scene)
&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;
[Siguiente](https://github.com/ironicnet/godot/wiki/tutorial_instancing_2)