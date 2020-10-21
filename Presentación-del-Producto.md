# Explicacion del producto# 
Queremos implementar una aplicación vinoteca para compartir a nivel social cuales son los mejores vinos del mercado. Debemos tener en cuenta que debe poder ejecutarse en cualquier dispositivo móvil del mercado.
La aplicación tendrá una línea de tiempo donde podremos ver los vinos mejor valorados, también dispondremos un mapa para poder ver geolocalizadas las bodegas donde se realiza el vino en cuestión.
Los usuarios pondrán buscar por vinos, usuarios o hashtag, lo usaremos para buscar el vino que queramos o agregar al usuario que nos apetezca, otra forma de agregar usuarios es mediante el código qr de estos.
La identificación la haremos mediante google o twitter o mediante un sistema propio, pero debe implementar ambos.
En lo referente al servidor almacenaremos remotamente todos los datos del usuario, será una base de datos tipo relacional, en el cual utilizaremos firebase o jwt para la autentificación. Al almacenamiento accederemos mediante el uso de una api rest que debe ser testeada con postman
