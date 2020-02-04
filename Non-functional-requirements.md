# REQUISITOS NO FUNCIONALES (RNF)
## Lenguajes y frameworks (Back-end)
Para el desarrollo de la aplicación, más precisamente el back-end de esta, se
cuenta con 5 servicios principales (en la siguiente sección se detalla la arquitectura).
A continuación se describen estos 5 servicios y las tecnologías con los cuales se
van a desarrollar.
### Microservicio de pedidos
Es el microservicio encargado de procesar las peticiones del cliente para
generar un pedido con los productos/promociones que haya seleccionado.
Será el encargado de gestionar para cada pedido: el usuario cliente que lo
solicitó, que productos incluye, la fecha en que se solicito, la fecha en que se
finalizó (si aplica), el estado en que se encuentra el pedido y su descripción o
anotaciones.
Este microservicio será construido mediante el entorno de ejecución de
javaScript Nodejs. En cuanto a la base de datos donde se almacenará la
información, será desarrollada en el motor de base de datos relacionales
MySQL.
### Microservicio de clientes y establecimientos
Es el microservicio encargado de procesar el perfil de los dos tipos de
usuarios de la aplicación: cliente y establecimiento. Involucra los
procedimientos necesarios para actualizar estos perfiles, almacenar esta
información consistentemente, y enviar dicha información a la capa de
presentación (más adelante) de forma adecuada.
Este microservicio será construido mediante el framework Express.js de
Nodejs. En cuanto a la base de datos donde se almacenará la información,
será desarrollada en el motor de base de datos de tipo noSQL conocido
como MongoDB.
### Microservicio Factura
Se encarga del manejo de las facturas, almacenado la suma total de la
factura y sumándole el costo del impuesto IVA
Este microservicio será construido mediante el framework de Python Django.
En cuanto a la base de datos donde se almacenará la información, será
desarrollada en el motor de base de datos relacional SQLite3.
### Microservicio de mensajería
Es el microservicio encargado de administrar la comunicación cliente y
establecimiento. Permitiendo una comunicación eficiente entre ambos
durante la ejecución de un pedido, y un tiempo después en caso de algún
comentario extraordinario (queja, reclamo, inquietud o sugerencia) del cliente
o establecimiento.
Este microservicio será construido mediante el framework Ruby on Rails.
En cuanto a la base de datos donde se almacenará la información, será
desarrollada en el motor de base de datos relacional conocido como
PostgreSQL.
### Microservicio de productos / publicaciones
Es el microservicio encargado de administrar los productos y promociones
que un establecimiento ofrece. Permite gestionar y almacenar información
que es de interés para el usuario, ofrece herramientas de filtros, búsqueda
por palabras clave y funciones acordes con el tipo de productos a partir del
tipo de establecimiento.
Este microservicio será construido mediante el entorno de ejecución de
javaScript Nodejs. En cuanto a la base de datos donde se almacenará la
información, será desarrollada en el motor de base de datos relacionales
MySQL.
## Lenguajes y frameworks (Front-end)
Para el desarrollo de la aplicación, en el lado del front-end, se realizó un consenso
entre todo el equipo que involucra a todos sus microservicios. Si bien, hay algunos
microservicios que cuentan con más de una vista, la verdad es que todas las vistas
están enlazadas entre sí. Por este y otros motivos, se decidió trabajar con el mismo
framework para front: Este es React.js.
Por su amplio uso y recepción positiva entre la comunidad de desarrolladores y
también por la versatilidad y extensa documentación que posee el lenguaje de
programación JavaScript.
## Estilo y patrones de arquitectura
El patrón de arquitectura para el desarrollo del proyecto es el patrón por capas, en
este caso microservicios con REST, de igual manera el estilo escogido es el de
capas con unión de un estilo orientado a servicios.
Para esta entrega se tendràn dos escenarios, uno que es el convencional, manejado
durante todos los sprints anteriores. Y un nuevo escenario, con los componentes
software escalados a 2 instancias.
## Plataforma (contenedores)
La aplicación será desplegada y ejecutada sobre plataformas web usando los
servicios de Google de ‘Computación en la nube’. Este servicio es comúnmente
conocido como Google Cloud.