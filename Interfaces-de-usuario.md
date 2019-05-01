## MockUps
### Pantalla de carga
La pantalla de carga será lo que se muestre cuando se inicie la aplicación mientras ésta carga su contenido.

<img src="https://raw.githubusercontent.com/wiki/Aletibazo/GymkhanaChain/images/Mockups/1_PantallaCarga.PNG" width="230" height="430" />

### Pantalla principal
En la pantalla principal, el usuario podrá ver las gymkhanas más cercanas a su posición actual, además de poder desplazarse por el mapa y buscar un lugar concreto.
Desde el menú se podrá desplazar a las diferentes partes de la aplicación, como la lista de gymkhanas creadas, las gymkhanas en las que se ha participado o las que se han guardado. Además también se podrá acceder a los ajustes y cerrar la sesión actual.

<img src="https://raw.githubusercontent.com/wiki/Aletibazo/GymkhanaChain/images/Mockups/2_PantallaPrincipal.PNG" width="460" height="430" />

### Mis gymkhanas
Desde la pantalla de "mis gymkhanas" se listarán las gymkhanas que han sido creadas por el usuario. En esta ventana se podrán editar las gymkhanas actuales o se podrán crear gymkhanas nuevas.

<img src="https://raw.githubusercontent.com/wiki/Aletibazo/GymkhanaChain/images/Mockups/5_MisGymkhanas.PNG" width="230" height="430" />

### Crear/Editar gymkhana
En esta vista se podrá crear o editar una gymkhana.
Está dividida en tres partes:
* Detalles generales: datos de la gymkhana como imagen, nombre, tipo de gymkhana, especificar si es o no accesible, etc.
* Puntos GIS: en esta parte se podrá añadir, eliminar y editar cada _checkpoint _de la gymkhana; especificando además los detalles de cada uno de los puntos.
* Privacidad: datos específicos de la gymkhana. Esta parte estará restringida y ofrecerá más funcionalidades a los usuarios _premium_.

<img src="https://raw.githubusercontent.com/wiki/Aletibazo/GymkhanaChain/images/Mockups/6_1_Crear_EditarGymkhana_General.PNG" width="690" height="430" />

### Detalles de una gymkhana
En esta pantalla se podrán ver los detalles concretos de cada gymkhana.

<img src="https://raw.githubusercontent.com/wiki/Aletibazo/GymkhanaChain/images/Mockups/7_DetallesGymkhana.PNG" width="230" height="430" />

### Punto de gymkhana
La pantalla de un punto de una gymkhana servirá para que el usuario pueda interactuar al llegar a punto un físico de la gymkhana en la que está participando.

De momento solo habrá dos tipos de puntos: texto y quiz.

 * Texto: el usuario podrá ver una imagen y leer el texto proporcionado por el creador de la gymkhana
<img src="https://raw.githubusercontent.com/wiki/Aletibazo/GymkhanaChain/images/Mockups/PointActivity_text.PNG" width="230" height="430" />

 * Quiz: el usuario podrá seleccionar una de las opciones para la pregunta propuesta para ese punto de la gymkhana
<img src="https://raw.githubusercontent.com/wiki/Aletibazo/GymkhanaChain/images/Mockups/PointActivity_quiz.PNG" width="230" height="430" />

### Perfil de usuario
En el perfil de usuario se podrán ver los detalles de cada persona, tales como el nombre de usuaio, el número de gymkhanas  en las que ha participado o los puntos "capturados"; además de otra información como el nivel o los logros conseguidos.

<img src="https://raw.githubusercontent.com/wiki/Aletibazo/GymkhanaChain/images/Mockups/4_Perfil.PNG" width="230" height="430" />

### Búsqueda avanzada
Desde la pantalla de búsqueda avanzada se ofrecen unos parámetros más exhaustivos para realizar búsquedas con filtros: nombre o localización de la gymkhana, tipo de gymkhana, número de puntos y mostrar solamente las gymkhanas accesibles.

<img src="https://raw.githubusercontent.com/wiki/Aletibazo/GymkhanaChain/images/Mockups/AdvancedSearch.PNG" width="230" height="430" />

### Ajustes
En la pantalla de ajustes cada usuario podrá seleccionar la configuración que más se ajuste.

Se podrá mostrar u ocultar la foto de del perfil de Google, así como cambiar el nombre del usuario o configurar el grado de precisión del GPS. Además, también se podrán activar o desactivar las notificaciones.

También se podrán ajustar algunos parámetros para hacer la aplicación más accesible, como sería el esquema de color o dejar activada por defecto la opción de que solamente se muestren las gymkhanas con puntos accesibles.

A mayores, desde esta pantalla también se podrá cerrar la sesión de Google, permitiendo así que el usuario pueda loguearse con otra cuenta.

<img src="https://raw.githubusercontent.com/wiki/Aletibazo/GymkhanaChain/images/Mockups/Settings.PNG" width="230" height="430" />

## UIs

### Pantalla Principal

La pantalla se ha creado siguiendo la plantilla de Basic Activity, que ya da hecha la barra superior y un botón flotante. Lo que se ha añadido es un RecyclerView en la parte de debajo que contiene tarjetas para cada una de las ventanas y se ha añadido un botón encima del que ya existía. A su vez se ha añadido un Fragment de Google Maps, representando el mapa que existe en el mockup.

<img src="https://raw.githubusercontent.com/wiki/Aletibazo/GymkhanaChain/images/UIs/PantallaPrincipal.png" height="430" />

### Crear/Editar gymkhana

Creada una actividad del tipo "Tabbed Activity", a la que se añade un _TabLayout_ para mostrar el nombre de cada vista a mostrar. Para cada pestaña se crea un fragmento independiente, que permite interactuar con el interfaz.

* Detalles generales.

En el layout de este fragmento se usa un _NestedScrollView_ para permitir desplazamiento en caso de que el contenido se salga de la pantalla, y luego todos los elementos visibles están dentro de un _ConstraintLayout_.

<img src="https://raw.githubusercontent.com/wiki/Aletibazo/GymkhanaChain/images/UIs/Crear_Gymkhana_General.png" height="430" />

### Crear/Editar gymkhana - Privacidad
Se han utilizado elementos como Spinners junto a código, CheckBox, etiquetas, etc para crear este fragmento. Todos los elementos visibles están dentro de un _ConstraintLayout_.

<img src="https://raw.githubusercontent.com/wiki/Aletibazo/GymkhanaChain/images/UIs/Editar_Gymkhana_Privacidad.jpg" height="430" />

### Perfil de usuario
Esta pantalla se ha realizado siguiendo la plantilla de BasicActivity que proporciona de base el layout de barra de app. El content esta compuesto por un ActivityLanding para contener las imágenes junto con el resto de etiquetas y controles aunados en un constraintLayout global. 

<img src="https://raw.githubusercontent.com/wiki/Aletibazo/GymkhanaChain/images/UIs/PantallaPerfil.PNG"
height="430" />

### Detlles gymkhana
En esta pantalla se ha usado la plantilla base _ConstraintLayout_, sobre la que se han ido añadiendo un _mapView_ para mostrar el mapa en el fondo de la pantalla, un _cardView_ sobre el que se muestran los botones y un _imageView_ que en el futuro tendrá la imagen definida por el usuario para esa gymkhana.

<img src="https://raw.githubusercontent.com/wiki/Aletibazo/GymkhanaChain/images/UIs/DetallesGymkhana.PNG"
height="430" />
