## Historias de usuario
Se describen las siguientes historias de usuario para el sistema:

1. #### Como arrendador quiero poder listar las solicitudes de alquiler de mis viviendas para poder gestionarlas más fácilmente.
    1. _Positivo_. El arrendador lista las solicitudes pendientes.
    1. _Negativo_. El inquilino, al no ser arrendador, no puede listar solicitud alguna. 
1. #### Como arrendador quiero poder aceptar o rechazar las solicitudes de alquiler de mis viviendas para poder alquilar la vivienda.
    1. _Positivo_. El arrendador acepta o rechaza las solicitudes pendientes.
    1. El inquilino, al no ser arrendador, no puede aceptar o rechazar solicitud alguna. 
1. #### Como demandante de piso quiero poder mandar solicitudes de alquiler para poder alquilar una vivienda.
    1. _Positivo_. El demandante escribe y envía las solicitud de alquiler al host.
    1. _Negativo_. El demandante no puede enviar una solicitud de alquiler de una vivienda si aún hay una solicitud de esa persona hacia dicha vivienda pendiente.
    1. _Negativo_. El inquilino no puede enviar una solicitud de alquiler de una vivienda al estar ya viviendo en otra vivienda.
    1. _Negativo_. El arrendador, al no ser demandante, no puede crear solicitudes.
1. #### Como administrador quiero poder ver el número de solicitudes totales, aceptadas y rechazadas para poder valorar el éxito de las negociaciones entabladas a través de la aplicación.
    1. _Positivo_. El administrador accede correctamente a información de las solicitudes totales, aceptadas y rechazadas.
    1. _Negativo_. Cualquier otro usuario, que no tiene rol de administrador, no puede acceder a las estadísticas de las solicitudes.
1. #### Como administrador quiero poder ver el porcentaje de solicitudes aceptadas y rechazadas para poder valorar el éxito de las negociaciones.
    1. _Positivo_. El administrador accede correctamente a la información de las solicitudes.
    1. _Negativo_. Cualquier otra persona, no tiene rol de administrador, por lo que no puede consultar los porcentajes.
1. #### Como administrador quiero poder consultar los inquilinos y arrendadores con mejores valoraciones del sistema para reconocer su trabajo.
    1. _Positivo_. El administrador consulta las estadísticas que le muestran a los inquilinos y arrendadores con mejores valoraciones.
    1. _Negativo_. Un usuario sin permisos de administrador intenta acceder a las estadísticas, pero no lo consigue al no tener los permisos necesarios.
1. #### Como administrador quiero poder revisar los perfiles y anuncios con más reportes para verificar si están o no permitidos.
    1. _Positivo_. El administrador revisa estos perfiles o anuncios de manera satisfactoria, decidiendo si se deben eliminar o no.
    1. _Negativo_. Un usuario sin permisos de administrador intenta revisar los reportes de los diferentes anuncios o perfiles, pero no puede hacerlo ya que no tiene los permisos suficientes.
1. #### Como administrador quiero poder crear, borrar y editar los pisos del sistema para realizar las labores de gestión y mantenimiento oportunas.
    1. _Positivo_. El administrador añade, edita y elimina de manera satisfactoria la entidad del sistema.
    1. _Negativo_. Un usuario intenta añadir, eliminar o eliminar una entidad, pero no tiene permisos suficientes para realizar esas acciones, por lo que no puede realizarlas satisfactoriamente.
1. #### Como administrador quiero poder crear, borrar y editar los anuncios del sistema para realizar las labores de gestión y mantenimiento oportunas.
    1. _Positivo_. El administrador añade, edita y elimina de manera satisfactoria la entidad del sistema.
    1. _Negativo_. Un usuario intenta añadir, eliminar o eliminar una entidad, pero no tiene permisos suficientes para realizar esas acciones, por lo que no puede realizarlas satisfactoriamente.
1. #### Como administrador quiero poder crear, borrar y editar las tareas del sistema para realizar las labores de gestión y mantenimiento oportunas.
    1. _Positivo_. El administrador añade, edita y elimina de manera satisfactoria la entidad del sistema.
    1. _Negativo_. Un usuario intenta añadir, eliminar o eliminar una entidad, pero no tiene permisos suficientes para realizar esas acciones, por lo que no puede realizarlas satisfactoriamente.
1. #### Como administrador quiero poder crear, borrar y editar las solicitudes del sistema para realizar las labores de gestión y mantenimiento oportunas.
    1. _Positivo_. El administrador añade, edita y elimina de manera satisfactoria la entidad del sistema.
    2. _Negativo_. Un usuario intenta añadir, eliminar o eliminar una entidad, pero no tiene permisos suficientes para realizar esas acciones, por lo que no puede realizarlas satisfactoriamente.
1. #### Como administrador quiero poder crear, borrar y editar las valoraciones del sistema para realizar las labores de gestión y mantenimiento oportunas.
    1. _Positivo_. El administrador añade, edita y elimina de manera satisfactoria la entidad del sistema.
    1. _Negativo_. Un usuario intenta añadir, eliminar o eliminar una entidad, pero no tiene permisos suficientes para realizar esas acciones, por lo que no puede realizarlas satisfactoriamente.
1. #### Como administrador quiero poder crear, borrar y editar los reportes del sistema para realizar las labores de gestión y mantenimiento oportunas.
    1. _Positivo_. El administrador añade, edita y elimina de manera satisfactoria la entidad del sistema.
    1. _Negativo_. Un usuario intenta añadir, eliminar o eliminar una entidad, pero no tiene permisos suficientes para realizar esas acciones, por lo que no puede realizarlas satisfactoriamente.
1. #### Como administrador quiero poder crear, borrar y editar las direcciones del sistema para realizar las labores de gestión y mantenimiento oportunas.
    1. _Positivo_. El administrador añade, edita y elimina de manera satisfactoria la entidad del sistema.
    1. _Negativo_. Un usuario intenta añadir, eliminar o eliminar una entidad, pero no tiene permisos suficientes para realizar esas acciones, por lo que no puede realizarlas satisfactoriamente.
1. #### Como usuario de la aplicación quiero poder reportar usuarios que hagan un mal uso de la aplicación para poder evitar problemas y malas experiencias con el uso de la misma.
    1. _Positivo_. El usuario de la aplicación detecta un anuncio o perfil falso o que contiene spam, y consigue reportarlo correctamente, por lo que se procede a eliminar ese perfil.
    1. _Negativo_. El usuario de la aplicación reporta un anuncio o perfil que no es falso o no contiene spam, por lo que no se elimina ese anuncio o perfil.
1. #### Como demandante de piso quiero poder ver los detalles de un anuncio y su correspondiente piso para decidir si alquilarlo.
    1. _Positivo_. El usuario visualiza la información del piso y del anuncio.
    1. _Negativo_. El usuario intenta visualizar la información de un piso o anuncio no publicado y no le es posible.
1. #### Como demandante de piso quiero que los inmuebles cuenten con un mínimo de 6 fotos para poder elegir más fácilmente a la hora de buscar piso.
    1. _Positivo_. La vivienda se registra en el sistema con el mínimo de fotos requerido y es aceptada.
    1. _Negativo_. La vivienda, al no cumplir con el mínimo, no puede ser publicada. Queda guardada como borrador hasta que se cumpla la restricción y pueda pasar a estar pública.
1. #### Como demandante de piso quiero que los inmuebles ofertados tengan el precio final del alquiler mensual desglosado para no tener sorpresas al pagar el alquiler.
    1. _Positivo_. El anuncio se registra en el sistema con el precio de alquiler desglosado en los distintos aspectos y es aceptada.
    1. _Negativo_. Al no ser establecido correctamente el desglose del alquiler en el anuncio, no es aceptado y no se puede publicar.
1. #### Como demandante de piso quiero que los inmuebles ofertados tengan publicada su ubicación exacta para poder llegar hasta ellos satisfactoriamente.
    1. _Positivo_. La vivienda se registra con su ubicación exacta y es aceptada.
    1. _Negativo_. La vivienda se rechaza al no quedar establecida su dirección exacta y válida.
1. #### Como inquilino quiero que los inmuebles ofertados tengan una descripción del mismo con información general de él de, como mínimo, 30 caracteres para poder decidir conociendo la máxima información posible.
    1. _Positivo_. La vivienda se registra con su descripción y es aceptada en el sistema.
    1. _Negativo_. La vivienda no se guarda con una descripción suficiente y por tanto no puede ser publicada hasta que se rellene.
1. #### Como inquilino quiero poder gestionar las tareas del hogar para facilitar la convivencia con los demás inquilinos.
    1. _Positivo_. El inquilino crea, edita y completa las tareas relacionadas con el cuidado de su vivienda de alquiler.
    1. _Negativo_. El host, al no ser inquilino, no podrá crear, editar o completar tareas del hogar.
    1. _Negativo_. El inquilino intenta crear una tarea con una fecha pasada, lo cual no está permitido, por lo que la tarea no se crea en el sistema.
1. #### Como usuario del sistema quiero tener un medio por el que comunicarme directamente con otros usuarios sin tener que proporcionar mis datos personales públicamente para proteger mi privacidad.
    1. _Positivo_. El usuario se pone en contacto con los usuarios del sistema a través de los mensajes.
    1. _Negativo_. La persona, al no ser parte del sistema como usuario registrado, no es capaz de ponerse en contacto con ningún usuario.
1. #### Como usuario del sistema quiero poder listar todos los anuncios de pisos y de otros inquilinos para poder visualizarlos fácilmente.
    1. _Positivo_. El usuario lista los anuncios.
    1. _Negativo_. La persona, al no estar registrada en el sistema, no puede listar los anuncios.
    1. _Negativo_. El usuario intenta listar anuncios que ya no están publicados al estar ya alquilado el piso, y no encontrará resultados.
1. #### Como usuario de la aplicación quiero poder publicar anuncios para poder encontrar inquilinos.
    1. _Positivo_. El usuario crea y publica un anuncio de una vivienda en alquiler o de demanda de compañeros.
    1. _Negativo_. La persona, al no ser usuario registrado del sistema, no podrá publicar anuncios.
1. #### Como usuario de la aplicación quiero poder publicar comentarios sobre los usuarios y viviendas existentes en el sistema para poder dar mi opinión.
    1. _Positivo_. El usuario del sistema comenta su opinión de los demás usuarios si ha tenido relación con ellos o viviendas en las que ha estado de inquilino.
    1. _Negativo_. La persona, al no ser usuario registrado del sistema, no podrá comentar acerca de usuarios o viviendas.
1. #### Como demandante de piso quiero que las viviendas tengan una valoración de su calidad para poder encontrar la mejor oferta.
    1. _Positivo_. Las viviendas son valoradas por los usuarios del sistema y dichas valoraciones son consultadas por los usuarios.
    1. _Negativo_. El inquilino, al no haber estado como inquilino en una vivienda no podrá valorarla.
1. #### Como host quiero poder tener como referencia una valoración sobre la persona interesada en mi inmueble para poder decidir a quien alquilárselo.
    1. _Positivo_. Los demandantes de piso son valorados por sus compañeros y arrendadores y dichas valoraciones son publicadas en el sistema para que los hosts las consulten.
    1. _Negativo_. El usuario, al no haber sido compañero de vivienda ni arrendador del usuario en cuestión, no podrá realizar una valoración sobre él.
1. #### Como inquilino quiero poder ver las valoraciones de los inquilinos que ya residen o van a residir en el piso para poder decidir si quiero convivir con ellos.
    1. _Positivo_. Los inquilinos son valorados por sus compañeros y hosts y dichas valoraciones son publicadas en el sistema para que los inquilinos las consulten.
    1. _Negativo_. La persona, al no ser usuario registrado del sistema, no puede acceder a las valoraciones de los inquilinos.
1. #### Como usuario quiero que solo se puedan realizar valoraciones de usuarios o inmuebles con los que se haya tenido alguna relación para evitar que estas sean falsas.
    1. _Positivo_. El inquilino de un inmueble intenta dejar una valoración sobre este y si puede al vivir en este.
    1. _Negativo_. Un host intenta valorar a un demandante con el que no ha tenido contacto pero no puede.
    1. _Negativo_. Un inquilino intenta valorar un inmueble en el que no ha vivido pero no puede.
    1. _Negativo_. Un inquilino que no ha vivido con otro intenta dejar una valoración sobre este pero no puede al no haber tenido contacto con el mismo.








