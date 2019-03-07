# Componentes Android

Detallamos los distintos componentes con los que construiremos la App (Activities, Services, Content Providers, Broadcast Receivers y Fragments).

## Componentes de la App

Decidimos utilizar una Actividad principal, que contiene el funcionamiento base de la aplicación (muestra gymkhanas cercanas, permite unirse a ellas y lanzar el resto de actividades) y manejará las vistas de "Pantalla de carga", "Pantalla principal" y "Mis gymkhanas" definidas en [Interfaces de usuario](https://github.com/Aletibazo/GymkhanaChain/wiki/Interfaces-de-usuario) en forma de Fragmentos. 

Una segunda Actividad mostrará los datos del perfil de usuario, que se corresponde con la vista "Perfil de usuario". 

La vista "Crear / Editar gymkhana" estará representada como una Activity y tres fragmentos, uno para cada pestaña.

También tenemos una Actividad para los puntos de una gymkhana, que permiten confirmar la "captura" de un punto cuando estamos participando en una gymkhana.

Por último, hemos decidido implementar un Servicio que comprobará en segundo plano la geolocalización del usuario y enviará una notificación en caso de que éste se encuentre a X metros de una gymkhana activa. Además, este Servicio permitirá hacer el seguimiento de una gymkhana en curso cuando el usuario bloquea el dispositivo o cambia de aplicación, enviándole notificaciones en caso de que aparezca algún evento.

### Lista de actividades
* Pantalla de carga -> MainActivity
* Ajustes
* Perfil
* Prueba al llegar al punto: cada tipo de punto tendría su actividad (de esta forma se puede modularizar fácilmente)
  * Texto + Quiz (fragments/tarjetas)
  * _Sacar foto (trabajos futuros)_
  * _Interacción usuario - Agitar dispositivo, etc (trabajos futuros)_
  * _AR (trabajos futuros)_
* Crear/editar gymkhana

### Lista de fragments
* Inicio sesión
* Pantalla principal _(mapa con lista de gymkhanas, etc)_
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

## Descripción de estados

Para cada componente, describimos el comportamiento a lo largo de su ciclo de vida.