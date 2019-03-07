# Componentes Android

Detallamos los distintos componentes con los que construiremos la App (Activities, Services, Content Providers, Broadcast Receivers y Fragments).

## Componentes de la App

Decidimos utilizar una Actividad principal, que contiene el funcionamiento base de la aplicación (muestra gymkhanas cercanas, permite unirse a ellas y lanzar el resto de actividades) y manejará las vistas de "Pantalla de carga", "Pantalla principal" y "Mis gymkhanas" definidas en [Interfaces de usuario](https://github.com/Aletibazo/GymkhanaChain/wiki/Interfaces-de-usuario) en forma de Fragmentos. 

Una segunda Actividad mostrará los datos del perfil de usuario, que se corresponde con la vista "Perfil de usuario". 

La vista "Crear / Editar gymkhana" estará representada como una Activity y tres fragmentos, uno para cada pestaña.

También tenemos una Actividad para los puntos de una gymkhana, que permiten confirmar la "captura" de un punto cuando estamos participando en una gymkhana.

Por último, hemos decidido implementar un Servicio que comprobará en segundo plano la geolocalización del usuario y enviará una notificación en caso de que éste se encuentre a X metros de una gymkhana activa. Además, este Servicio permitirá hacer el seguimiento de una gymkhana en curso cuando el usuario bloquea el dispositivo o cambia de aplicación, enviándole notificaciones en caso de que aparezca algún evento.

## Descripción de estados

Para cada componente, describimos el comportamiento a lo largo de su ciclo de vida.