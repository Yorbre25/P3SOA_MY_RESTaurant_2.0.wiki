### Se define Servicio como:
El software que realiza tareas automatizadas, responde a eventos de hardware o escucha solicitudes de datos de otros programas.
### Tipos de servicios:
Se trabajará con los siguientes tipos de servicios
- De datos:Permiten el acceso y la manipulación de datos almacenados
- De negocio: Proporcionan funcionalidades específicas relacionadas con los procesos de negocio de una organización.
- De acceso: Facilitan el acceso a recursos y funcionalidades específicas de sistemas externos o legados.
- De infraestructura: Ofrecen funcionalidades relacionadas con la infraestructura tecnológica subyacente, como servicios de autenticación, autorización, gestión de sesiones, registro y supervisión. 
### Interfaces requeridas***
Cada servicio deberá comunicarse a través del estandar REST
### Modelo de información semántica de alto nivel
La aplicación necesita guardar un registro de sus usuarios (Nombre, correo, contraseña) y el nivel de privilegios. Además, la aplicación debe guardar las reservaciones por usuario y un menu del local.
Puede que se necesite compartir el nivel de privilegio del usuario entre los diferentes servicios, como por ejemplo entre el sistema de reserva y el sistema de registro de usuarios.
### Inventario inicial de servicios
