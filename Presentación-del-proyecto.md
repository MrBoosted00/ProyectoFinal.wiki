# Explicacion del proyecto
Queremos implementar una aplicación vinoteca para compartir a nivel social cuales son los mejores vinos del mercado. Debemos tener en cuenta que debe poder ejecutarse en cualquier dispositivo móvil del mercado.
La aplicación tendrá una línea de tiempo donde podremos ver los vinos mejor valorados, también dispondremos un mapa para poder ver geolocalizadas las bodegas donde se realiza el vino en cuestión.
Los usuarios pondrán buscar por vinos, usuarios o hashtag, lo usaremos para buscar el vino que queramos o agregar al usuario que nos apetezca, otra forma de agregar usuarios es mediante el código qr de estos.
La identificación la haremos mediante google o twitter o mediante un sistema propio, pero debe implementar ambos.
En lo referente al servidor almacenaremos remotamente todos los datos del usuario, será una base de datos tipo relacional, en el cual utilizaremos firebase o jwt para la autentificación. Al almacenamiento accederemos mediante el uso de una api rest que debe ser testeada con postman
# Estudio de mercado
Con este estudio trataremos de ver y entender que otras aplicaciones existen hoy en día en el mercado para ofrecer unos servicios semejantes a nuestra aplicación de vinoteca, y también para saber diferenciarnos de ellos.
En primer lugar, explicaremos lo que deseamos que realice nuestra aplicación, que en este caso seria el de reunir los distintos vinos subidos por distintos usuarios, con la valoración de estos y su localización en lugar geográfico.
Con este estudio lo que queremos conseguir es ver la demanda actual que existe de productos de este tipo e informarnos de las distintas aplicaciones que existen como competencia.
Las distintas aplicaciones que he encontrado en este estudio de mercado son las siguientes:
-Vinos & Vinos: se trata de una aplicación en la que puedes guardar tus vinos y guardar en lugar donde los has tomado, puedes puntuarlos y enviárselos a los amigos. Nuestra principal diferencia frente a este producto es que puedes compartirlo con cualquier persona que use la aplicación mediante el uso de hastagh, ademas que se indica la zona de procedencia del vino geolocalizada.
-Vino, Mi Vinoteca: Esta aplicación consiste en una lista para reunir tus vinos y valorarlos, permite compartir la lista de estos, la principal diferencia de nuestro
-Vivino: Este producto escanea vinos y te permite ver los detalles como tipo de uva, procedencia… Se diferencia de nuestro producto conforme a que no puedes valorar ni elaborar listas con tus vinos, ni muchos menos geolocalizarlos
# Valor de producto
Todas las aplicaciones antes mencionadas tienen semejanzas con la nuestra, sin embargo nuestra aplicación tiene mas características que ofrecer frente a las otras además de tener diseño intuitivo que permite al usuario saber lo que hace en cada momento lo cual puede ser un aditivo para obtener usuarios frente a las demás.