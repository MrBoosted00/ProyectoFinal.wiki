# Análisis de los Requisitos
Dentro del analisis de requisistos tenemos que diferenciar entre requisitos funcionales, no funcionales y de información
Los requisitos funcionales seria las funciones que tendria nuestra aplicación
Los no funcionales serian aquellos los que no requieran de tener una funcion en nuestra aplicacion
Los requisitos de información seria la informacion sensible que podriamos guardar
## Requisitos Funcionales
* RF1 Debe tener una línea de tiempo donde ver los vinos valorados
* RF2 Tendremos un mapa donde tener geolocalizadas las bodegas con sus vinos
* RF3 Usaremos al cámara para subir una foto o haremos uso de la galería
* RF4 Tendremos un sistema que escaneara el código de barras del vino, lo cual nos llevara a su ficha si esta creado para poner nuestra valoración, o nos llevara a una ficha para añadirlo en caso de que no este
* RF5 Podremos agregar usuarios  mediante código Qr o buscando su nombre
* RF6 El sistema de creación de cuentras podrá ser propio y deberá añadir los sistemas de autorización de Google y Twitter
* RF7 Almacenaremos los datos remotamente en un servidor en una base de datos no relacional
* RF8 Haremos uso de una API REST para acceder al almacenamiento
## Requisitos No Funcionales
* RNF1 Compatibilidad- la aplicación debe ser compatible en cualquier dispositivo móvil que utilizemos.
* RNF2 Utilizaremos Kotlin como lenguaje para la aplicación móvil, haremos uso de Kotlin native para que pueda ser compatible con IOS
* RNF3 El uso de la API REST lo realizaremos mediante SpringBoot
* RNF4 Utilizaremos Firebase para la autorización
## Requisitos de Información
* RI1 De los vinos guardaremos su código de barras, su nombre y su bodega geolocalizada
* RI2 De los usuarios guardaremos su nombre de usuario, su nombre y su fecha de nacimiento, ademas de la localización en la cual añadió el vino en cuestión.
# Análisis de escenarios
Vamos a analizar los actores y los posibles escenarios que se presentaran en la aplicación
El actor que hemos encontrado en esta aplicación seria el Usuario y el Usuario no registrado, estos tomarían tomaría relación con los siguientes casos de uso
## Inicio de la aplicación
Cuando el usuario inicie la aplicación podrá registrarse en caso de ser Usuario no registrado o Iniciar Sesión en caso de estar registrado

![](https://github.com/MrBoosted00/ProyectoFinal/blob/master/Diagramas/Diagrama%20de%20inicio%20de%20aplicacion.png)
## Caso de uso: Perfil de usuario
Se dará cuando el usuario acceda a su perfil
![](https://github.com/MrBoosted00/ProyectoFinal/blob/master/Diagramas/Perfil.png)
## Caso de uso: Pantalla de inicio
Cuando el usuario se registre o inicie sesión en la aplicación le aparecerá la pantalla de inicio donde tendrá varios posibles casos de uso a los que acceder
![](https://github.com/MrBoosted00/ProyectoFinal/blob/master/Diagramas/Diagrama%20de%20pantalla%20de%20inicio.png)
## Caso de uso: Búsqueda del usuario
Este caso se dará cuando el usuario quiera Buscar, podrá buscar por hashtag, por vino o por usuario.
![](https://github.com/MrBoosted00/ProyectoFinal/blob/master/Diagramas/Diagrama%20de%20busqueda.png)
## Caso de uso: Escaneo de código
A la hora de escanear un código el usuario podrá escanear un código QR para ver el perfil de otro usuario y agregarlo si así lo desea o podrá consultar un vino que haya escaneado mediante el escaneo de su código de barras, en caso de que este vino no exista le aparecerá una ventana para añadir el vino
![](https://github.com/MrBoosted00/ProyectoFinal/blob/master/Diagramas/Diagrama%20Usuario%20escaneo%20codigos.png)