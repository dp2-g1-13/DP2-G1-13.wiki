## Historias de usuario
Se describen las siguientes historias de usuario para el sistema:

1. #### Como arrendador quiero poder aceptar o rechazar las solicitudes de alquiler de mis viviendas para poder alquilar el piso.
    1. _Positivo_. El arrendador acepta o rechaza las solicitudes pendientes.
    1. _Negativo_. El inquilino, al no ser arrendador, no puede aceptar o rechazar solicitud alguna.
1. #### Como arrendador quiero poder gestionar mis solicitudes de alquiler desde un mismo lugar para tener mayor comodidad a la hora de cerrar tratos con inquilinos.
    1. _Positivo_. El arrendador consulta todas sus solicitudes en el sistema.
    1. _Negativo_. El inquilino, al no ser arrendador, no puede consultar solicitudes.
1. #### Como demandante de piso quiero poder mandar solicitudes de alquiler para poder alquilar una vivienda.
    1. _Positivo_. El demandante escribe y envía las solicitud de alquiler al arrendador.
    1. _Negativo_. El arrendador, al no ser demandante, no puede crear solicitudes.
1. #### Como demandante de piso quiero que los inmuebles cuenten con un mínimo de fotos para poder elegir más fácilmente a la hora de buscar piso.
    1. _Positivo_. La vivienda se registra en el sistema con el mínimo de fotos requerido y es aceptada.
    1. _Negativo_. La vivienda, al no cumplir con el mínimo, no es aceptada por el sistema y por tanto no se puede crear.
1. #### Como demandante de piso quiero que los inmuebles ofertados tengan el precio final del alquiler mensual desglosado para no tener sorpresas al pagar el alquiler.
    1. _Positivo_. El anuncio se registra en el sistema con el precio de alquiler desglosado en los distintos aspectos y es aceptada.
    1. _Negativo_. Al no ser establecido correctamente el desglose del alquiler en el anuncio, no es aceptado y no se puede crear.
1. #### Como demandante de piso quiero que los inmuebles ofertados tengan publicada su ubicación exacta para poder navegar hasta él satisfactoriamente.
    1. _Positivo_. La vivienda se registra con su ubicación exacta y es aceptada.
    1. _Negativo_. La vivienda se rechaza al no quedar establecida su dirección exacta y válida.
1. #### Como demandante de piso quiero que los inmuebles ofertados tengan un mínimo de datos sobre ellos para facilitar la decisión.
    1. _Positivo_. La vivienda se registra en el sistema con más de los datos mínimos establecidos y es guardada.
    1. _Negativo_. La vivienda, al no ser especificados suficientes datos sobre ella, no es aceptada en el sistema.
1. #### Como inquilino quiero poder gestionar las tareas del hogar para facilitar la convivencia con los demás inquilinos.
    1. _Positivo_. El inquilino crea, edita y completa las tareas relacionadas con el cuidado de su vivienda de alquiler.
    1. _Negativo_. El arrendador, al no ser inquilino, no podrá crear, editar o completar tareas del hogar.
1. #### Como demandante de piso quiero que las viviendas tengan una valoración de su calidad para poder encontrar la mejor oferta.
    1. _Positivo_. Las viviendas son valoradas por los usuarios del sistema y dichas valoraciones son consultadas por los usuarios.
    2. _Negativo_. La vivienda no tiene valoraciones, por lo que los usuarios no pueden consultar ninguna.
1. #### Como arrendador quiero poder tener como referencia una valoración sobre la persona interesada en mi inmueble para poder decidir a quien alquilarselo.
    1. _Positivo_. Los demandantes de piso son valorados por sus compañeros y arrendadores y dichas valoraciones son publicadas en el sistema para que los arrendadores las consulten.
    1. _Negativo_. El demandante de piso no tiene valoraciones, por lo que el arrendador no tiene una referencia sobre la persona.
1. #### Como demandante de piso quiero poder acceder a las valoraciones de los inquilinos que ya residen o van a residir en el piso para poder decidir si quiero convivir con ellos.
    1. _Positivo_. Los inquilinos son valorados por sus compañeros y arrendadores y dichas valoraciones son publicadas en el sistema para que los arrendadores las consulten.
    1. _Negativo_. Los inquilinos no tienen valoraciones, por lo que el demandante de piso no puede consultarlas.
1. #### Como usuario de la aplicación quiero poder publicar anuncios para poder encontrar compañeros de piso o inquilinos más fácilmente.
    1. _Positivo_. El usuario crea y publica un anuncio de una vivienda en alquiler o de demanda de compañeros.
    1. _Negativo_. La persona, al no ser usuario registrado del sistema, no podrá publicar anuncios.
1. #### Como usuario de la aplicación quiero poder publicar comentarios de los usuarios y viviendas existentes en el sistema para poder dar mi opinión.
    1. _Positivo_. El usuario del sistema comenta su opinión de los demás usuarios si ha tenido relación con ellos o viviendas en las que ha estado de inquilino.
    1. _Negativo_. La persona, al no ser usuario registrado del sistema, no podrá comentar acerca de usuarios o viviendas.
    1. _Negativo_. El usuario, al no tener relación con un usuario, no puede comentar acerca de él, ni podrá comentar sobre una vivienda en la que no ha sido inquilino.
1. #### Como usuario de la aplicación quiero poder controlar la privacidad de mi perfil y de mis publicaciones siempre que sea posible.
    1. _Positivo_. El usuario es capaz de controlar la privacidad de sus publicaciones desde la interfaz de usuario.
    1. _Negativo_. La persona, al no ser usuario registrado del sistema, no puede controlar la privacidad de las publicaciones.
1. #### Como usuario de la aplicación quiero poder reportar anuncios y perfiles falsos o que hagan un mal uso del sistema para mantener la aplicación seria y profesional.
    1. _Positivo_. El usuario de la aplicación detecta un anuncio o perfil falso o que contiene spam, y consigue reportarlo correctamente, por lo que se procede a eliminar ese anuncio o perfil falso.
    1. _Negativo_. El usuario de la aplicación reporta un anuncio o perfil que no es falso o no contiene spam, por lo que no se elimina ese anuncio o perfil.
1. #### Como usuario del sistema quiero tener un medio por el que comunicarme directamente con otros usuarios sin tener que proporcionar mis datos personales públicamente para proteger mi privacidad.
    1. _Positivo_. El usuario se pone en contacto con los usuarios del sistema a través de los mensajes.
    1. _Negativo_. La persona, al no ser parte del sistema como usuario registrado, no es capaz de ponerse en contacto con ningún usuario.
1. #### Como administrador quiero poder ver estadísticas sobre las solicitudes para poder valorar el éxito de las negociaciones entabladas a través de la aplicación.
    1. _Positivo_. El administrador accede correctamente a las estadísticas de las solicitudes.
    1. _Negativo_. Cualquier otro usuario, que no tiene rol de administrador, no puede acceder a las estadísticas de las solicitudes.
1. #### Como administrador quiero poder administrar todas las entidades del sistema para realizar las labores de gestión y mantenimiento oportunas.
    1. _Positivo_. El administrador añade, edita y elimina de manera satisfactoria una entidad cualquiera del sistema.
    1. _Negativo_. Un usuario intenta añadir, eliminar o eliminar una entidad, pero no tiene permisos suficientes para realizar esas acciones, por lo que no puede realizarlas satisfactoriamente.
1. #### Como administrador quiero poder revisar los perfiles y anuncios con más reportes para verificar si están o no permitidos.
    1. _Positivo_. El administrador revisa estos perfiles o anuncios de manera satisfactoria, decidiendo si se deben eliminar o no.
    1. _Negativo_. Un usuario sin permisos de administrador intenta revisar los reportes de los diferentes anuncios o perfiles, pero no puede hacerlo ya que no tiene los permisos suficientes.
1. #### Como administrador quiero poder consultar los inquilinos y arrendadores con mejores valoraciones del sistema para reconocer su trabajo.
    1. _Positivo_. El administrador consulta las estadísticas que le muestran a los inquilinos y arrendadores con mejores valoraciones.
    1. _Negativo_. Un usuario sin permisos de administrador intenta acceder a las estadísticas, pero no lo consigue al no tener los permisos necesarios.