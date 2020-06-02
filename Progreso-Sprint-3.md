* **Nivel de acabado presentado**

El nivel de acabado presentado en este Sprint es de 10 puntos.

* **Justificación de cómo se han ido consiguiendo los requisitos del nivel**
**señalado y de qué ha hecho cada pareja**

Comenzamos con la implementación de funcionalidades hasta el 85% de historias de usuarios implementadas (aunque realmente conseguimos implementar un poco más). Una vez implementadas las nuevas funcionalidades, les realizamos los tests unitarios correspondientes. Una vez hecho, proseguimos con las pruebas de integración (también a un servicio externo), las pruebas end-to-end a los controladores usando  tanto la base de datos mysql como la h2, y por último, las pruebas de interfaz de usuario utilizando cucumber en todas ellas.

Lo que ha realizado cada uno está señalado en cada una de las historias de usuario de la wiki de este proyecto. Se incluyen en la historia realizada tanto la implementación como los tests de dicha historia.

* **Análisis retrospectivo del sprint, incluyendo una reflexión de cómo ha ido el sprint**
**por parte del grupo en general y de cada pareja en particular y los esfuerzos (en**
**horas) dedicadas por cada miembro del equipo**

Este Sprint también ha resultado satisfactorio ya que no nos hemos encontrado con muchos problemas a la hora de realizar los tests. También hemos tenido más tiempo para hacerlos debido a que en el Sprint anterior adelantamos un poco el trabajo. Ha sido muy importante repartir bien el trabajo entre el grupo y ayudarnos mutuamente para conseguir la máxima calidad en el código desarrollado.

Reflexión Daniel Sánchez: En este sprint implementamos el resto de funcionalidades que faltaban e hicimos test de integración y de ui de las mismas. Ha sido algo más problemático que el anterior ya que hemos tenido problemas con los test de integración, que al lanzarlos en travis no funcionaban, mientras que en local sí, y ha sido bastante complicado de arreglar. Además al terminar la implementación tuvimos que rehacer varios test ya que el código había cambiado casi completamente en ciertos puntos del proyecto. Horas invertidas: ~50h.

Reflexión José Ramón Fernández: Como en el sprint anterior adelantamos bastante trabajo, al implementar más de lo requerido, en este sprint hemos tenido menos carga de trabajo, lo cual personalmente he agradecido. Estoy muy contento porque hemos terminado con toda la implementación del sistema, y por tanto con todos los tests unitarios, así como los tests que había que realizar para este sprint: integración, E2E, y tests de UI. Personalmente, la dificultad principal ha sido la implementación de los tests de UI, ya que no ha tenido nada que ver con cualquier otro tests que haya hecho nunca. Además, Travis CI me ha dado muchos dolores de cabeza con algunos tests de integración. Horas invertidas: 52 horas.

Reflexión Jorge Raposo: En este Sprint nos hemos centrado en hacer pruebas al código, y en mi caso quedé muy satisfecho ya que el código se comportó acorde a lo esperado y no tuvimos que arreglar a penas errores. También considero muy utiles los tests de UI con cucumber, ya que son muy intuitivos de construir y prueban el sistema tal y como va a ser usado. Lo malo es que aún habiendo puesto tanto hincapié en realizar las historias de usuario lo mejor posible, hemos tenido que rehacer y ajustar algunas para que el sistema sea consistente y tenga sentido en todos sus ámbitos, lo cual nos quitó un poco de tiempo. Horas invertidas: 43h.