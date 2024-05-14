# Bus de Datos
En este caso, como se puede evidenciar en el uso practico y tomando como referencia el proyecto anterior, existe un tiempo de respuesta mucho mas lento, esto se debe como tal a la inclusión del bus, como se explico en nuestra implementación, el bus no esta optimizado para request que requieran una espera inmediata o que se queden esperando por un tiempo limite a esperar una respuesta. En este caso, se puede notar como de forma directa, la mayoria de nuestros servicios caen en estas caracteristicas, por lo tanto una arquitectura con cola de mensajería directamente no es la optima. 

Una manera de solucionar esto es utilizar esta cola de mensajería con Pub/Sub unicamente para los servicios que se encajen con caracteristicas optimas, por ejemplo, una alteración mediante que el servicio de reservaciones envie un correo tiempo despues al realizar la solicitud. 

