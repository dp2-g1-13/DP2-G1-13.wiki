* **Nivel de acabado presentado**

El nivel de acabado presentado en este Sprint es de 10 puntos.

* **Justificación de cómo se han ido consiguiendo los requisitos del nivel**
**señalado y de qué ha hecho cada pareja**

Este Sprint lo hemos comenzado realizando las pruebas de rendimiento a todas las historias de usuario con temporizadores y simuladores de interración humana. También se han añadido feeders con datos a aquellos tests que incluían datos en la aplicación a la hora de ejecutarse. Por último, por cada test de rendimiento se ha incluido un informe de los resultados. También se ha realizado profiling a 4 historias de usuario diferentes en base a los resultados obtenidos de los tests de rendimiento y seguidamente se han refactorizado para mejorar el rendimiento y la calidad del diseño. Adicionalmente, gracias al profiling, se ha mejorado el rendimiento enormemente de la aplicación global cambiando la manera que tenía el sistema de recuperar objetos de la base de datos, lo que provocaba excesivas consultas a la base de datos. También se ha refactorizado el código solucionando todos los malos olores que SonarQube marcaba, mejorando enormemente su calidad. Por último, se ha enlazado SonarCloud con TravisCI para que se ejecute el análisis del código por cada build.

Lo que ha realizado cada uno está señalado en cada una de las historias de usuario de la wiki de este proyecto. Se incluyen en la historia realizada tanto la implementación como los tests de rendimiento de dicha historia. El profiling, refactoring y el arreglo de los malos olores se ha realizado en conjunto.

* **Análisis retrospectivo del sprint, incluyendo una reflexión de cómo ha ido el sprint**
**por parte del grupo en general y de cada pareja en particular y los esfuerzos (en**
**horas) dedicadas por cada miembro del equipo**

Este Sprint es el que hemos realizado con mayores complicaciones, fundamentalmente por falta de tiempo, ya que ha coincidido con el final del curso y con los exámenes finales de las demás asignaturas. A su vez, también ha requerido de mucho tiempo la realización de toda la documentación pertinente, aunque al final hemos podido realizar la entrega con éxito.

Reflexión Daniel Sánchez: Este sprint diría que ha sido casi más problemático que el anterior, entre otras cosas por lo comentado anteriormente, y también debido a problemas a la hora de realizar los scripts de Scala, puesto que hemos tenido que buscar alternativas para solucionar un problema con las restricciones implementadas en algunas entidades a la hora de hacer los test, ya que por ejemplo, no podías crear más de una solicitud para el mismo piso, entonces necesitabamos que en cada ejecución del test se cree un piso para que el usuario pueda hacer la request. Finalmente, hemos podido solucionar todos los problemas y acabar el proyecto satisfactoriamente. Horas invertidas: ~55h.

Reflexión José Ramón Fernández: Los tests de rendimiento nos han permitido encontrar un error generalizado en todo el sistema, el cual hemos solucionado aplicando el análisis de profiling a ciertas historias de usuario. El rendimiento ha mejorado exponencialmente gracias a estos procedimientos. No he encontrado problemas al realizar los tests de rendimiento ni el profiling, ya que aunque son herramientas que nunca he usado, son bastante intuitivas y sencillas; además, Scala es bastante parecido a Java, así que no ha sido complicado usar y modificar esos scripts. Las refactorizaciones de código tampoco ha sido un problema, ya que las hemos visto en otra asignatura, por lo que ya estaba familizarizado con el tema. Horas invertidas: 37 horas.

Reflexión Jorge Raposo: Gracias a aplicar el profiling, hemos podido detectar las consultas abusivas a la base de datos y ponerle arreglo, lo cual ha mejorado enormemente el rendimiento del sistema en general. También poseemos ahora un código con mayor calidad por la refactorización realizada siguiendo el criterio de Sonar Cloud. Si que es verdad que nos hubiera gustado contar con más tiempo, ya que debido a la situación excepcional vivida nos hemos visto abrumados con mucha carga de trabajo por parte de esta y otras asignaturas. Horas invertidas: 42h.