### Se define Servicio como:
El software que realiza tareas automatizadas, responde a eventos de hardware o escucha solicitudes de datos de otros programas.
### Tipos de servicios:
Se trabajará con los siguientes tipos de servicios
- De datos:Permiten el acceso y la manipulación de datos almacenados
- De negocio: Proporcionan funcionalidades específicas relacionadas con los procesos de negocio de una organización.
- De acceso: Facilitan el acceso a recursos y funcionalidades específicas de sistemas externos o legados.
- De infraestructura: Ofrecen funcionalidades relacionadas con la infraestructura tecnológica subyacente, como servicios de autenticación, autorización, gestión de sesiones, registro y supervisión. 
- De presentación: Se encarga de interactuar directamente con los usuarios finales a través de la interfaz 
### Interfaces requeridas
Cada servicio deberá comunicarse a través del estandar REST por medio de un bus de comunicación. Para la implementación del bus se utilizará sub/pub de google cloud. Este bus de comunicación se encargará de comunicar todos los servicios excepto el backend y frontend
### Modelo de información semántica de alto nivel
La aplicación necesita guardar un registro de sus usuarios (Nombre, correo, contraseña) y el nivel de privilegios. Además, la aplicación debe guardar las reservaciones por usuario y un menu del local.
Puede que se necesite compartir el nivel de privilegio del usuario entre los diferentes servicios, como por ejemplo entre el sistema de reserva y el sistema de registro de usuarios.
### Inventario inicial de servicios
- Comunicación: El Backend tranfiere y procesa las peticiones de los usuarios que vienen del frontend
- De negocios: Servicios que cumplen las funciones principales de la aplicación, como recomendar platillos, reservar mesas etc.
- De infraestructura: En este caso el servicio de autentificación se encarga del inicio de sesión y la autoización de acceso de los usuarios
- De presentación: El fronten despliega una interfaz con la que el usuario interactua.
![Servicios_RESTaurant_2 0 drawio](https://github.com/Yorbre25/P3SOA_MY_RESTaurant_2.0/assets/62673860/0b5463ef-31ad-4cf7-9d79-e7a89701f4f3)
### Modelo comercial de alto nivel
A continuación se esquematizan las principales funciones del sistema


![ModeloComercial drawio (1)](https://github.com/Yorbre25/P3SOA_MY_RESTaurant_2.0/assets/62673860/37181353-3466-4242-87d6-3ef5e8806f05)
### Proceso de identificación, especificación y diseño de servicios
- Análisis de Requerimientos: El equipo de desarrollo colabora con los propietarios del restaurante para identificar los requisitos clave del sistema, como la capacidad de gestionar reservaciones, mostrar el menú en línea y garantizar la seguridad de los datos del cliente.
- Diseño de la Arquitectura: Se diseña una arquitectura orientada a servicios que separa las funcionalidades del sistema en componentes independientes y reutilizables. Cada servicio se desarrolla y despliega de manera independiente, lo que permite una mayor flexibilidad y escalabilidad.
- Desarrollo Iterativo: El equipo de desarrollo sigue un enfoque iterativo para construir y probar cada uno de los servicios por separado. Se utilizan tecnologías modernas y frameworks adecuados para garantizar un desarrollo eficiente y de alto rendimiento.
- Integración y Pruebas: Una vez que todos los servicios individuales están completos, se integran para formar el sistema completo. Se realizan pruebas exhaustivas para garantizar que todos los componentes funcionen correctamente juntos y cumplan con los requisitos del restaurante.
### Proceso del ciclo de vida de la arquitectura
El ciclo de vida consiste de implementación, pruebas y despliegue.
Para cada implementación se realizaran pruebas unitarias que vefiquen el correcto funcionamiento. Además, a cada nueva implementación se le harán pruebas de integración. Cada nueva implementación deberá cumplir con las pruebas unitarias y de integración correspondientes antes de ser acoplado al programa principal. Una vez se hayan realizado los pasos anteriores se configurara la infraestructura necesaria, como lo es los balanceadores de carga, bases de datos, etc.
### Roadmap
A continuación se muestra un esquema general de las tareas más importantes y su secuancialidad
![Roadmap drawio](https://github.com/Yorbre25/P3SOA_MY_RESTaurant_2.0/assets/62673860/8f090d8e-7699-42ab-8808-b8f3c0f0920b)
