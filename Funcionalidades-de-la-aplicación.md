# Elementos multimedia

Hemos identificado dos casos claros en los que necesitaremos el uso de elementos multimedia:

* Modificar la imagen de una gymkhana
* Modificar la imagen de un punto dentro de una gymkhana

Para esto hemos decidido que implementaremos dos **funcionalidades** en la aplicación, de forma que ambas permitan realizar las dos acciones anteriores:

* **Sacar fotos con la cámara del dispositivo**
* **Seleccionar una imagen de la galería de fotos**

Adicionalmente, y como trabajo futuro (en caso de tener suficiente tiempo se implementaría junto con las anteriores), identificamos dos funcionalidades adicionales.

* Crear una actividad que permita sacar una foto de un lugar para completar un punto de una gymkhana
* Añadir funcionalidades de **realidad aumentada** para poder completar puntos de gymkhanas haciendo uso de estas

# Funcionalidades de geolocalización

En un primer análisis, identificamos tres funcionalidades de geolocalización:

* Gymkhanas cercanas a la localización del usuario
* Posicionamiento en tiempo real del usuario para hacer seguimiento de la gymkhana
* Escoger puntos en el mapa al crear / editar gymkhanas

# Necesidades / funcionalidades de almacenamiento

Necesitaremos las siguientes funcionalidades de acceso a almacenamiento:

* Acceso de escritura al almacenamiento externo del dispositivo para guardar las imágenes capturadas con la cámara.
* Acceso al almacenamiento interno para guardar las preferencias de la aplicación mediante SharedPreferences

Para guardar información de las gymkhanas y que los usuarios puedan acceder a éstas desarrollaremos una API Rest para que la App pueda realizar consultas contra el servidor. 
Dentro del servidor, los datos estarán almacenados en una base de datos relacional (postgres, mariaDB, aún por definir).

También guardaremos datos del progreso de los jugadores (nivel, logros, estadísticas...) con la API de Google Play Games Services.

# Funcionalidades de sensorizado
No se contempla la utilización de sensórica para la primera versión completa de la aplicación. 
Sin embargo, no se descarta que en un futuro se vayan a emplear sensores como giroscopios, acelerómetros y demás cuando se añadan nuevos tipos de puntos en las gymkhanas.

Alguna de esas funcionalidades podrían ser:
* Movimiento del dispositivo: realizar captura de gestos por parte del usuario (mover, girar, agitar móvil, etc)
* Incorporar actividades que involucren AR (rotaciones, medidor de temperatura y batería)
* Movimientos del usuario (giroscopio, etc)
* Monitorización del dispositivo: consulta de sensores de temperatura y uso de batería para activar y desactivar funcionalidades de la aplicación automáticamente