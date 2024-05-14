# Implementacion de buses

## Herramienta utilizada
En este caso se procede utilizar PUB/SUB de google como herramienta para el diseño del bus.

En este caso se deben de considerar elementos básicos en dicha herramienta
* Topic: Constituye el elemento base, correspondiento por decirlo asi, al punto donde las request de todos los publisher llegan, en este caso, despues de llegar a este elemento, se introducen en una cola posterior, para luego ser repartida a cada uno de los suscriptores
* Filtro: En este caso, el filtro significa cuales de las solicitudes almacenadas se redirigiran a cada uno de los suscriptores
* Suscriptores: Son aquellos que finalmente realizan el procesamiento de las solicitudes
* Schema: Es un formato que deben de seguir las solicitudes ingresadas al topic, si el schema no se cumple la solicitud es rechazada

### Tipos de suscriptores
* Push: En este caso a este tipo de suscriptores la cola de forma automatica, al recibir la solicitud, envia dicha suscripcion a un endpoint especificado, en nuestro caso, en el diagrama se representara con un color verde
* Pull: En este caso, como su nombre lo indica, el suscriber debe de realizar la solicitud de pull a la cola por si mismo. En este caso se representaran en color rojo


## Nuestra solución
En este caso, para nuestra solución se genera un bus y una serie de suscripciones con cada uno de los distintos filtros especificados, por otro lado, los suscriptores corresponden a cada una de las funciones seleccionadas, particularmente, cabe resaltar que las funciones de auth no se realizaron mediante esto

Como una nota importante, se puede notar que en este caso, el backend es tanto el requester o publisher como uno de los suscriptores, en este caso, esto se debe a que dado la arquitectura esperada de PUB SUB, esta se encuentra mejor optimizado para soluciones del tipo asincronico, como podria ser un sistema de reservaciones el cual envia una respuesta tiempo despues de la solicitud. El problema principal, es que despues de que la cola de mensajeria envia el mensaje a uno de los suscriptores, este no espera la respuesta, por lo que en este caso, el backend envia una solicitud y luego mediante su suscripción de pull, espera un mensaje devuelta, publicado por los suscriptores tambien en la cola. Es decir, de cierta manera cada una de las funciones corresponde tanto a un publisher como un suscriptor



![Blank diagram (1)](https://github.com/Yorbre25/P3SOA_MY_RESTaurant_2.0/assets/54720338/3f0f212e-607d-4486-8cde-07d6f725215b)
