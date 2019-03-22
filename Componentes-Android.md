# Componentes Android

Detallamos los distintos componentes con los que construiremos la App (Activities, Services, Content Providers, Broadcast Receivers y Fragments).

## Componentes de la App

Decidimos utilizar una Actividad principal, que contiene el funcionamiento base de la aplicación (muestra gymkhanas cercanas, permite unirse a ellas y lanzar el resto de actividades) y manejará las vistas de "Pantalla de carga", "Pantalla principal" y "Mis gymkhanas" definidas en [Interfaces de usuario](https://github.com/Aletibazo/GymkhanaChain/wiki/Interfaces-de-usuario) en forma de Fragmentos.

Una segunda Actividad mostrará los datos del perfil de usuario, que se corresponde con la vista "Perfil de usuario".

La vista "Crear / Editar gymkhana" estará representada como una Activity y tres fragmentos, uno para cada pestaña.

También tenemos una Actividad para los puntos de una gymkhana, que permiten confirmar la "captura" de un punto cuando estamos participando en una gymkhana.

Por último, hemos decidido implementar un Servicio que comprobará en segundo plano la geolocalización del usuario y enviará una notificación en caso de que éste se encuentre a X metros de una gymkhana activa. Además, este Servicio permitirá hacer el seguimiento de una gymkhana en curso cuando el usuario bloquea el dispositivo o cambia de aplicación, enviándole notificaciones en caso de que aparezca algún evento.

### Lista de actividades
* Pantalla de carga -> MainActivity - **Posiblemente haya que realizar alguna actividad en background para recuperar la información de las gymkhanas**
* Ajustes -> SettingsActivity
* Perfil
* Prueba al llegar al punto: cada tipo de punto tendría su actividad (de esta forma se puede modularizar fácilmente)
  * Texto + Quiz (fragments/tarjetas)
  * _Sacar foto (trabajos futuros)_
  * _Interacción usuario - Agitar dispositivo, etc (trabajos futuros)_
  * _AR (trabajos futuros)_
* Crear/editar gymkhana

### Lista de fragments
* Inicio sesión
* Pantalla principal _(mapa con lista de gymkhanas, etc)_ - **Posible actividad en background para las comprobaciones blockchain cuando se está en partida**
* Lista de gymkhanas
* Detalles gymkhana: _estas subdivisiones aún están por definir (Fragment vs CardView)_
  * Información gymkhana
  * Información punto de la gymkhana
* Búsqueda avanzada de gymkhanas
* Diálogo reportar gymkhana/punto/usuario con diferentes opciones
* Detalles gymkhana _(dentro de Crear/editar gymkhana)_
* Puntos GIS
* Privacidad

### Servicios
* Notificaciones: seguimiento de la geolocalización del usuario para comprobar si estás a 50-100m y avisar de gymkhanas próximas

### Content Providers
En principio no hay: nuestra aplicación no proporciona información que sea útil para otras aplicaciones, por lo que no tiene que estar disponible ni pendiente de nada

### Broadcast Receiver
* Maps -> Compartir punto -> Abrir con nuestra app para crear gymkhana

### Relacion entre los componentes
[[images/RelacionComponentes.png]]

## Descripción de estados

Para cada componente, describimos el comportamiento a lo largo de su ciclo de vida.

<table class="tg">
  <tr>
    <th class="tg-0pky">Actividad 'MainActivity'</th>
    <th class="tg-c3ow" colspan="2"> Actividad que se carga al iniciar la aplicación, que muestra el interfaz principal desde el que acceder a todas las funcionalidades </th>
  </tr>
  <tr>
    <td class="tg-baqh" colspan="3" style="text-align: center;">Estados del ciclo de vida</td>
  </tr>
  <tr>
    <td class="tg-0pky">Created</td>
    <td class="tg-c3ow" colspan="2"> Cuando se crea la actividad, arrancamos el inicio de sesión y otros procesos que se ejecutarán una vez para preparar la aplicación (localización). Lanzamos el primer fragmento a mostrar, que puede ser 'LoginFragment' o 'MapFragment' </td>
  </tr>
  <tr>
    <td class="tg-0pky">Started</td>
    <td class="tg-c3ow" colspan="2"> Aquí podríamos inicializar código que permita mantener el interfaz de usuario. </td>
  </tr>
  <tr>
    <td class="tg-0pky">Resumed</td>
    <td class="tg-c3ow" colspan="2"> En este estado ejecutamos la aplicación de forma normal. Recargamos el estado de la aplicación en caso de volver del estado Paused o Stopped (a través de Started). También se encarga de gestionar los fragmentos, cambiando de uno a otro en función de la lógica de cada uno. </td>
  </tr>
  <tr>
    <td class="tg-0lax">Paused</td>
    <td class="tg-0lax" colspan="2"> Liberamos recursos que se estén utilizando en este momento, como por ejemplo la localización. </td>
  </tr>
  <tr>
    <td class="tg-0lax">Stopped</td>
    <td class="tg-0lax" colspan="2"> Guardamos el estado actual de la aplicación para que se pueda recuperar en caso de ejecutarse onRestart(). Nos quedamos con el fragmento que se está ejecutando, datos sobre la partida en curso si procede... </td>
  </tr>
</table>

<table class="tg">
  <tr>
    <th class="tg-0pky">Actividad 'SettingsActivity'</th>
    <th class="tg-c3ow" colspan="2"> Actividad que se carga al entrar en los ajustes de la aplicación, permitiendo ver y modificar los mismos.</th>
  </tr>
  <tr>
    <td class="tg-baqh" colspan="3" style="text-align: center;">Estados del ciclo de vida</td>
  </tr>
  <tr>
    <td class="tg-0pky">Created</td>
    <td class="tg-c3ow" colspan="2"> Cuando se crea la actividad, cargamos los distintos datos que se mostrarán al usuario acerca de los ajustes de la aplicación.</td>
  </tr>
  <tr>
    <td class="tg-0pky">Started</td>
    <td class="tg-c3ow" colspan="2"> </td>
  </tr>
  <tr>
    <td class="tg-0pky">Resumed</td>
    <td class="tg-c3ow" colspan="2"> En este estado ejecutamos la aplicación de forma normal, permitiendo al usuario ver sus ajustes y modificarlos. Recargamos el estado de la aplicación en caso de volver del estado Paused o Stopped (a través de Started).</td>
  </tr>
  <tr>
    <td class="tg-0lax">Paused</td>
    <td class="tg-0lax" colspan="2"> Liberamos recursos que se estén utilizando en este momento, como por ejemplo la localización. </td>
  </tr>
  <tr>
    <td class="tg-0lax">Stopped</td>
    <td class="tg-0lax" colspan="2"> Guardaremos las distintas modificaciones realizadas para que se pueda recuperar en caso de ejecutarse onRestart().</td>
  </tr>
</table>

<table class="tg">
  <tr>
    <th class="tg-0pky">Actividad 'ProfileActivity'</th>
    <th class="tg-c3ow" colspan="2"> Actividad que se carga al entrar en el perfil de usuario, permitiendo ver y modificar su información.</th>
  </tr>
  <tr>
    <td class="tg-baqh" colspan="3" style="text-align: center;">Estados del ciclo de vida</td>
  </tr>
  <tr>
    <td class="tg-0pky">Created</td>
    <td class="tg-c3ow" colspan="2"> Cuando se crea la actividad, cargamos los distintos datos que se mostrarán al usuario acerca de su información personal.</td>
  </tr>
  <tr>
    <td class="tg-0pky">Started</td>
    <td class="tg-c3ow" colspan="2"> </td>
  </tr>
  <tr>
    <td class="tg-0pky">Resumed</td>
    <td class="tg-c3ow" colspan="2"> En este estado ejecutamos la aplicación de forma normal, permitiendo al usuario ver su información y poder modificar parte de ella. Recargamos el estado de la aplicación en caso de volver del estado Paused o Stopped (a través de Started).</td>
  </tr>
  <tr>
    <td class="tg-0lax">Paused</td>
    <td class="tg-0lax" colspan="2"> Liberamos recursos que se estén utilizando en este momento, como por ejemplo la localización. </td>
  </tr>
  <tr>
    <td class="tg-0lax">Stopped</td>
    <td class="tg-0lax" colspan="2"> Guardaremos las distintas modificaciones realizadas para que se pueda recuperar en caso de ejecutarse onRestart().</td>
  </tr>
</table>

<table class="tg">
  <tr>
    <th class="tg-0pky">Actividad 'PointActivity'</th>
    <th class="tg-c3ow" colspan="2"> Actividad que se carga al encontrarse un jugador cerca de un punto de control sin completar de la gymkana en la que participa.</th>
  </tr>
  <tr>
    <td class="tg-baqh" colspan="3" style="text-align: center;">Estados del ciclo de vida</td>
  </tr>
  <tr>
    <td class="tg-0pky">Created</td>
    <td class="tg-c3ow" colspan="2"> Carga del contenido de la prueba al crear la actividad.</td>
  </tr>
  <tr>
    <td class="tg-0pky">Started</td>
    <td class="tg-c3ow" colspan="2"> </td>
  </tr>
  <tr>
    <td class="tg-0pky">Resumed</td>
    <td class="tg-c3ow" colspan="2"> En este estado ejecutamos la aplicación de forma normal, se muestra al usuario tanto los controles de inicio de prueba como se recarga su estado en caso de tener que regresar desde Paused o Stopped mientras se ejecutaba la prueba.</td>
  </tr>
  <tr>
    <td class="tg-0lax">Paused</td>
    <td class="tg-0lax" colspan="2"> Si procede se liberan recursos que se han estado usando (sensores, geolocalización) en función del tipo de punto de control del que se trate. </td>
  </tr>
  <tr>
    <td class="tg-0lax">Stopped</td>
    <td class="tg-0lax" colspan="2"> Se capturan y guardan las operaciones de la prueba realizadas y el estado de la misma para que se pueda recuperar en onRestart().</td>
  </tr>
</table>

<table class="tg">
  <tr>
    <th class="tg-0pky">Actividad 'CreateGymkActivity'</th>
    <th class="tg-c3ow" colspan="2"> Actividad que se carga al entrar en creado o edición de gymkana desde listado y donde se creara una nueva o se editará la seleccionada</th>
  </tr>
  <tr>
    <td class="tg-baqh" colspan="3" style="text-align: center;">Estados del ciclo de vida</td>
  </tr>
  <tr>
    <td class="tg-0pky">Created</td>
    <td class="tg-c3ow" colspan="2"> Cuando se crea la actividad, se recuperan la información de la gymkana si esta en modo edición y se instancian los fragmentos relacionados a esta.</td>
  </tr>
  <tr>
    <td class="tg-0pky">Started</td>
    <td class="tg-c3ow" colspan="2"> </td>
  </tr>
  <tr>
    <td class="tg-0pky">Resumed</td>
    <td class="tg-c3ow" colspan="2"> Estado de ejecución de la aplicación normal, se muestra al usuario el formulario edición, los controles para editar detalles, puntos y privacidad y la información de la gymkana si ya estaba creada.
</td>
  </tr>
  <tr>
    <td class="tg-0lax">Paused</td>
    <td class="tg-0lax" colspan="2"> Liberamos recursos que se han estado usando como geolocalización.</td>
  </tr>
  <tr>
    <td class="tg-0lax">Stopped</td>
    <td class="tg-0lax" colspan="2"> Se guardan los cambios realizados hasta el momento en el formulario para que se pueda recuperar en caso de ejecutarse onRestart(), se guarda el estado de los fragmentos de edición sobre los que se estaban haciendo modificaciones.</td>
  </tr>
</table>


<table class="tg">
  <tr>
    <th class="tg-0pky">Fragmento 'SessionInitFragment'</th>
    <th class="tg-c3ow" colspan="2"> Fragmento que permite el inicio de sesión en caso de que no se haya iniciado.</th>
  </tr>
  <tr>
    <td class="tg-baqh" colspan="3" style="text-align: center;">Estados del ciclo de vida</td>
  </tr>
  <tr>
    <td class="tg-0pky">Attached</td>
    <td class="tg-c3ow" colspan="2"> Comprobamos que la actividad que gestiona este fragmento ha implementado su interfaz. En caso contrario no se podrá pasar al siguiente estado. Se crea el listener para el interfaz. </td>
  </tr>
  <tr>
  <tr>
    <td class="tg-0pky">Created</td>
    <td class="tg-c3ow" colspan="2">  Iniciamos el cuadro de diálogo con los tipos de inicio de sesión posibles en nuestra aplicación. </td>
  </tr>
    <td class="tg-0lax">ViewCreated</td>
    <td class="tg-0lax" colspan="2"> Cargamos la vista de este fragmento desde el archivo de layout que corresponda. </td>
  </tr>
  <tr>
    <td class="tg-0pky">Started</td>
    <td class="tg-c3ow" colspan="2"> </td>
  </tr>
  <tr>
    <td class="tg-0pky">Resumed</td>
    <td class="tg-c3ow" colspan="2">  </td>
  </tr>
  <tr>
    <td class="tg-0lax">Paused</td>
    <td class="tg-0lax" colspan="2"> Liberamos recursos que se estén utilizando en este momento. </td>
  </tr>
  <tr>
    <td class="tg-0lax">Stopped</td>
    <td class="tg-0lax" colspan="2">  </td>
  </tr>
  <tr>
    <td class="tg-0lax">Detached</td>
    <td class="tg-0lax" colspan="2"> Liberamos el listener del fragmento. </td>
  </tr>
</table>

<table class="tg">
  <tr>
    <th class="tg-0pky">Fragmento 'MapFragment'</th>
    <th class="tg-c3ow" colspan="2"> Fragmento que muestra un mapa, tanto para la pantalla principal como para cuando estamos participando en una gymkhana </th>
  </tr>
  <tr>
    <td class="tg-baqh" colspan="3" style="text-align: center;">Estados del ciclo de vida</td>
  </tr>
  <tr>
    <td class="tg-0pky">Attached</td>
    <td class="tg-c3ow" colspan="2"> Comprobamos que la actividad que gestiona este fragmento ha implementado su interfaz. En caso contrario no se podrá pasar al siguiente estado. Se crea el listener para el interfaz. </td>
  </tr>
  <tr>
  <tr>
    <td class="tg-0pky">Created</td>
    <td class="tg-c3ow" colspan="2">  Iniciamos la vista del mapa con la información previa, si existe, sobre geolocalización, clasificación, otros participantes, etc. </td>
  </tr>
    <td class="tg-0lax">ViewCreated</td>
    <td class="tg-0lax" colspan="2"> Cargamos la vista de este fragmento desde el archivo de layout que corresponda e inicializamos las interacciones con el mapa. </td>
  </tr>
  <tr>
    <td class="tg-0pky">Started</td>
    <td class="tg-c3ow" colspan="2"> Aquí podríamos inicializar código que permita mantener el interfaz de usuario. </td>
  </tr>
  <tr>
    <td class="tg-0pky">Resumed</td>
    <td class="tg-c3ow" colspan="2">  </td>
  </tr>
  <tr>
    <td class="tg-0lax">Paused</td>
    <td class="tg-0lax" colspan="2"> Liberamos recursos que se estén utilizando en este momento, como por ejemplo la localización. </td>
  </tr>
  <tr>
    <td class="tg-0lax">Stopped</td>
    <td class="tg-0lax" colspan="2"> Guardamos el estado de la partida para poderla recuperar en caso de que se destruya el fragmento. </td>
  </tr>
  <tr>
    <td class="tg-0lax">Detached</td>
    <td class="tg-0lax" colspan="2"> Liberamos el listener del fragmento. </td>
  </tr>
</table>

<table class="tg">
  <tr>
    <th class="tg-0pky">Fragmento 'ListGymkFragment'</th>
    <th class="tg-c3ow" colspan="2"> Fragmento que permite al usuario ver sus gymkhanas creadas, en las que ha participado o las realizadas.</th>
  </tr>
  <tr>
    <td class="tg-baqh" colspan="3" style="text-align: center;">Estados del ciclo de vida</td>
  </tr>
  <tr>
    <td class="tg-0pky">Attached</td>
    <td class="tg-c3ow" colspan="2"> Comprobamos que la actividad que gestiona este fragmento ha implementado su interfaz. En caso contrario no se podrá pasar al siguiente estado. Se crea el listener para el interfaz. </td>
  </tr>
  <tr>
  <tr>
    <td class="tg-0pky">Created</td>
    <td class="tg-c3ow" colspan="2">  Iniciamos la lista con todas las gymkhanas pertinentes. </td>
  </tr>
    <td class="tg-0lax">ViewCreated</td>
    <td class="tg-0lax" colspan="2"> Cargamos la vista de este fragmento desde el archivo de layout que corresponda. </td>
  </tr>
  <tr>
    <td class="tg-0pky">Started</td>
    <td class="tg-c3ow" colspan="2"> </td>
  </tr>
  <tr>
    <td class="tg-0pky">Resumed</td>
    <td class="tg-c3ow" colspan="2">  </td>
  </tr>
  <tr>
    <td class="tg-0lax">Paused</td>
    <td class="tg-0lax" colspan="2"> Liberamos recursos que se estén utilizando en este momento. </td>
  </tr>
  <tr>
    <td class="tg-0lax">Stopped</td>
    <td class="tg-0lax" colspan="2"> </td>
  </tr>
  <tr>
    <td class="tg-0lax">Detached</td>
    <td class="tg-0lax" colspan="2"> Liberamos el listener del fragmento. </td>
  </tr>
</table>

<table class="tg">
  <tr>
    <th class="tg-0pky">Fragmento 'PointsGymkFragment'</th>
    <th class="tg-c3ow" colspan="2"> Fragmento que permite al usuario ver y editar información relativa a la ubicación de los puntos que forman la gymkhana.</th>
  </tr>
  <tr>
    <td class="tg-baqh" colspan="3" style="text-align: center;">Estados del ciclo de vida</td>
  </tr>
  <tr>
    <td class="tg-0pky">Attached</td>
    <td class="tg-c3ow" colspan="2"> Comprobamos que la actividad que gestiona este fragmento ha implementado su interfaz. En caso contrario no se podrá pasar al siguiente estado. Se crea el listener para el interfaz. </td>
  </tr>
  <tr>
  <tr>
    <td class="tg-0pky">Created</td>
    <td class="tg-c3ow" colspan="2">Se carga la información de todos los puntos que forman la gymkahana en el mapa.</td>
  </tr>
    <td class="tg-0lax">ViewCreated</td>
    <td class="tg-0lax" colspan="2"> Cargamos la vista de este fragmento desde el archivo de layout que corresponda, colocando los puntos en el mapa. </td>
  </tr>
  <tr>
    <td class="tg-0pky">Started</td>
    <td class="tg-c3ow" colspan="2"> </td>
  </tr>
  <tr>
    <td class="tg-0pky">Resumed</td>
    <td class="tg-c3ow" colspan="2"> Se permite añadir y modificar la ubicación de los puntos que forman la gymkhana.</td>
  </tr>
  <tr>
    <td class="tg-0lax">Paused</td>
    <td class="tg-0lax" colspan="2"> Liberamos recursos que se estén utilizando en este momento, como por ejemplo la localización. </td>
  </tr>
  <tr>
    <td class="tg-0lax">Stopped</td>
    <td class="tg-0lax" colspan="2">Guardamos la información que se esté modificando o añadiendo por si se destruye el fragmento.</td>
  </tr>
  <tr>
    <td class="tg-0lax">Detached</td>
    <td class="tg-0lax" colspan="2"> Liberamos el listener del fragmento. </td>
  </tr>
</table>

<table class="tg">
  <tr>
    <th class="tg-0pky">Fragmento 'PrivacyGymkFragment'</th>
    <th class="tg-c3ow" colspan="2"> Fragmento que permite al usuario ver y editar información relativa a la privacidad de su gymkhana, así como el tipo de gymkhana.</th>
  </tr>
  <tr>
    <td class="tg-baqh" colspan="3" style="text-align: center;">Estados del ciclo de vida</td>
  </tr>
  <tr>
    <td class="tg-0pky">Attached</td>
    <td class="tg-c3ow" colspan="2"> Comprobamos que la actividad que gestiona este fragmento ha implementado su interfaz. En caso contrario no se podrá pasar al siguiente estado. Se crea el listener para el interfaz. </td>
  </tr>
  <tr>
  <tr>
    <td class="tg-0pky">Created</td>
    <td class="tg-c3ow" colspan="2">Iniciamos la lista con toda la información relativa a la privacidad de la gymkhana, así como el tipo de gymkhana. </td>
  </tr>
    <td class="tg-0lax">ViewCreated</td>
    <td class="tg-0lax" colspan="2"> Cargamos la vista de este fragmento desde el archivo de layout que corresponda. </td>
  </tr>
  <tr>
    <td class="tg-0pky">Started</td>
    <td class="tg-c3ow" colspan="2"> </td>
  </tr>
  <tr>
    <td class="tg-0pky">Resumed</td>
    <td class="tg-c3ow" colspan="2">  </td>
  </tr>
  <tr>
    <td class="tg-0lax">Paused</td>
    <td class="tg-0lax" colspan="2"> Liberamos recursos que se estén utilizando en este momento. </td>
  </tr>
  <tr>
    <td class="tg-0lax">Stopped</td>
    <td class="tg-0lax" colspan="2">Guardamos la información que se esté modificando por si se destruye el fragmento.</td>
  </tr>
  <tr>
    <td class="tg-0lax">Detached</td>
    <td class="tg-0lax" colspan="2"> Liberamos el listener del fragmento. </td>
  </tr>
</table>

<table class="tg">
  <tr>
    <th class="tg-0pky">Fragmento 'DetailsGymkFragment'</th>
    <th class="tg-c3ow" colspan="2">Fragmento que permite al usuario ver y editar información general de la gymkhana como el nombre, la imagen y el tipo de gymkhana.</th>
  </tr>
  <tr>
    <td class="tg-baqh" colspan="3" style="text-align: center;">Estados del ciclo de vida</td>
  </tr>
  <tr>
    <td class="tg-0pky">Attached</td>
    <td class="tg-c3ow" colspan="2">Comprobamos que la actividad que gestiona este fragmento ha implementado su interfaz. En caso contrario no se podrá pasar al siguiente estado. Se crea el listener para el interfaz.</td>
  </tr>
  <tr>
  <tr>
    <td class="tg-0pky">Created</td>
    <td class="tg-c3ow" colspan="2">Iniciamos la lista con el tipo de gymkhana.</td>
  </tr>
    <td class="tg-0lax">ViewCreated</td>
    <td class="tg-0lax" colspan="2">Cargamos la vista de este fragmento desde el archivo de layout que corresponda.</td>
  </tr>
  <tr>
    <td class="tg-0pky">Started</td>
    <td class="tg-c3ow" colspan="2"> </td>
  </tr>
  <tr>
    <td class="tg-0pky">Resumed</td>
    <td class="tg-c3ow" colspan="2">  </td>
  </tr>
  <tr>
    <td class="tg-0lax">Paused</td>
    <td class="tg-0lax" colspan="2">Liberamos recursos que se estén utilizando en este momento. </td>
  </tr>
  <tr>
    <td class="tg-0lax">Stopped</td>
    <td class="tg-0lax" colspan="2">Guardamos la información que se esté modificando por si se destruye el fragmento.</td>
  </tr>
  <tr>
    <td class="tg-0lax">Detached</td>
    <td class="tg-0lax" colspan="2">Liberamos el listener del fragmento. </td>
  </tr>
</table>

<table class="tg">
  <tr>
    <th class="tg-0pky">Fragmento 'InfoGymkFragment'</th>
    <th class="tg-c3ow" colspan="2">Fragmento que permite al usuario ver información general de la gymkhana como el nombre, la imagen y el tipo de gymkhana, así como unirse a una Gymkhana, guardarla o reportarla.</th>
  </tr>
  <tr>
    <td class="tg-baqh" colspan="3" style="text-align: center;">Estados del ciclo de vida</td>
  </tr>
  <tr>
    <td class="tg-0pky">Attached</td>
    <td class="tg-c3ow" colspan="2">Comprobamos que la actividad que gestiona este fragmento ha implementado su interfaz. En caso contrario no se podrá pasar al siguiente estado. Se crea el listener para el interfaz.</td>
  </tr>
  <tr>
  <tr>
    <td class="tg-0pky">Created</td>
    <td class="tg-c3ow" colspan="2">Iniciamos la lista con el tipo de gymkhana.</td>
  </tr>
    <td class="tg-0lax">ViewCreated</td>
    <td class="tg-0lax" colspan="2">Cargamos la vista de este fragmento desde el archivo de layout que corresponda.</td>
  </tr>
  <tr>
    <td class="tg-0pky">Started</td>
    <td class="tg-c3ow" colspan="2"> </td>
  </tr>
  <tr>
    <td class="tg-0pky">Resumed</td>
    <td class="tg-c3ow" colspan="2">Se permite activar una gymkhana, guardarla o reportarla. Si se pulsa un punto de la gymkhana se actualiza la tarjeta con la información del punto.</td>
  </tr>
  <tr>
    <td class="tg-0lax">Paused</td>
    <td class="tg-0lax" colspan="2">Liberamos recursos que se estén utilizando en este momento.</td>
  </tr>
  <tr>
    <td class="tg-0lax">Stopped</td>
    <td class="tg-0lax" colspan="2"></td>
  </tr>
  <tr>
    <td class="tg-0lax">Detached</td>
    <td class="tg-0lax" colspan="2">Liberamos el listener del fragmento. </td>
  </tr>
</table>

<table class="tg">
  <tr>
    <th class="tg-0pky">Fragmento 'ReportDialog'</th>
    <th class="tg-c3ow" colspan="2">Diálogo que mostrará una lista de opciones por las que reportar y un mensaje.</th>
  </tr>
  <tr>
    <td class="tg-baqh" colspan="3" style="text-align: center;">Estados del ciclo de vida</td>
  </tr>
  <tr>
    <td class="tg-0pky">Attached</td>
    <td class="tg-c3ow" colspan="2">Comprobamos que la actividad que gestiona este diálogo ha implementado su interfaz. En caso contrario no se podrá pasar al siguiente estado. Se crea el listener para el interfaz.</td>
  </tr>
  <tr>
  <tr>
    <td class="tg-0pky">Created</td>
    <td class="tg-c3ow" colspan="2">Iniciamos la lista con el tipo de reporte.</td>
  </tr>
    <td class="tg-0lax">ViewCreated</td>
    <td class="tg-0lax" colspan="2">Cargamos la vista de este diálogo desde el archivo de layout que corresponda.</td>
  </tr>
  <tr>
    <td class="tg-0pky">Started</td>
    <td class="tg-c3ow" colspan="2"> </td>
  </tr>
  <tr>
    <td class="tg-0pky">Resumed</td>
    <td class="tg-c3ow" colspan="2"> </td>
  </tr>
  <tr>
    <td class="tg-0lax">Paused</td>
    <td class="tg-0lax" colspan="2">Liberamos recursos que se estén utilizando en este momento.</td>
  </tr>
  <tr>
    <td class="tg-0lax">Stopped</td>
    <td class="tg-0lax" colspan="2">Guardamos la información que se esté modificando por si se destruye el diálogo.</td>
  </tr>
  <tr>
    <td class="tg-0lax">Detached</td>
    <td class="tg-0lax" colspan="2">Liberamos el listener del diálogo. </td>
  </tr>
</table>
