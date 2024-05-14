# Implementacion de buses

## Herramienta utilizada
En este caso se procede utilizar PUB/SUB de google como herramienta para el diseño del bus.

En este caso se deben de considerar elementos básicos en dicha herramienta
* Topic: Constituye el elemento base, correspondiento por decirlo asi, al punto donde las request de todos los publisher llegan, en este caso, despues de llegar a este elemento, se introducen en una cola posterior, para luego ser repartida a cada uno de los suscriptores
* Filtro: En este caso, el filtro significa cuales de las solicitudes almacenadas se redirigiran a cada uno de los suscriptores
* Suscriptores: Son aquellos que finalmente realizan el procesamiento de las solicitudes

### Tipos de suscriptores
* Push: En este caso a este tipo de suscriptores 
![Blank diagram](https://github.com/Yorbre25/P3SOA_MY_RESTaurant_2.0/assets/54720338/8dd3b4ca-5257-4681-a554-49da362be37a)
