Aquí se plasman los modelos que definen la arquitectura propuesta.
# Iteracion 1
## Contexto
![Context](https://raw.githubusercontent.com/arti4109-arquitectura-de-software/g1-reto1-2020-01-mati-g1/master/docs/context.svg)

En el diagrama se plasman cinco actores principales 
* Vendedor (Genera ordenes de venta) .
* Comprador (Genera órdenes de compra).
* Operador del sistema (Configura las especificaciones de los activos e ingresa órdenes de Compra/Venta al sistema). 
* Administrador del sistema
* Analista de datos

Tianguix tendrá tres entradas: 
* Órdenes de compra
* Órdenes de venta 
* Activos: serán ingresadas al sistema a través de un API. 

Además tendrá Notificaciones a los actores como salida.

El procesamiento de esta información se realiza cada que llega una nueva orden al sistema o se cancela una orden existente, denominado emparejamiento.
Tianguix ofrece la posibilidad de extraer información estadística a través del motor de analítica.

Por fuera del alcance se encuentran
* Interfaz gráfica
* Settlement
* Servidor de mensajería

# Iteración 2
## Vista Funcional

![Components diagram loop 1](https://raw.githubusercontent.com/arti4109-arquitectura-de-software/g1-reto1-2020-01-mati-g1/master/docs/COMPONENTS_I1.svg)

Aplicando una arquitectura orientada a eventos, en el diagrama se puede identificar como componente principal un bus de eventos encargado de recibir los hechos ocurridos sobre una orden de compra/venta y notificarle a los componentes interesados para que realicen el procesamiento que les compete. 

El emparejador se suscribe a los eventos de ingreso y cancelación de órdenes y encargara de ejecutar el algoritmo de emparejamiento configurado. 

El notificador se encarga de generar la notificación y enviársela a un sistema especializado en el envío de mensajería a clientes finales. 

El receptor de ordenes se encarga de generar un identificador que hace las veces de turno para la orden que se va a crear, una vez reciba la orden con el turno asignado este crea un evento en la cola de mensajería con la nueva orden.

EL servidor de mensajería es un componente externo a Tianguix y se encarga de enviar la notificación al cliente final

## Vista Despligue
![Deployment diagram](https://raw.githubusercontent.com/arti4109-arquitectura-de-software/g1-reto1-2020-01-mati-g1/master/docs/DEPLOYMENT_I1.svg)

En el diagrama se puede observar el despliegue de los componentes descritos en el diagrama de componentes.

El receptor de ordenes, el motor de analítica, la cola de mensajería y el notificador están desplegados en maquinas independientes.

El emparejador, la base de datos se encuentran desplegadas en la misma maquina con el fin de reducir latencia en la comunicación de los componentes al no tener que hacer saltos de red.

## Vista Concurrencia
### Diagrama de despliegue
![Concurrency diagram](https://raw.githubusercontent.com/arti4109-arquitectura-de-software/g1-reto1-2020-01-mati-g1/master/docs/concurrency_I1.svg)

En el diagrama se puede observar el comportamiento de ejecución de los componentes.

El motor de analítica, receptor de ordenes, emparejador y notificador, se plantean que corran entre 1 o 3 procesos con el fin de tener la capacidad todo el volumen de carga acordada.

La cola de mensajería y base de datos se ejecutan en un único proceso para cada una, para mantener la consistencia de los datos.
### Diagrama de estado
![](https://raw.githubusercontent.com/arti4109-arquitectura-de-software/g1-reto1-2020-01-mati-g1/master/docs/estados_I1.svg)

Una orden de compra o venta en Tianguix, pasaría por tres estados: Recibida, Almacenada y Emparejada. La transición en el primer cambio de estado (recibida-almacenada) hace referencia al proceso de recepción de la orden por parte del sistema, y la transición al último estado (almacenada-emparejada) corresponde al momento final cuando la orden ha sido emparejada.

# Iteración 3
## Vista Funcional
![](https://github.com/arti4109-arquitectura-de-software/g1-reto1-2020-01-mati-g1/raw/master/docs/Diagrama_de_componentes_(emparejador).svg)

El motor de emparejamiento fue diseñado siguiendo un estilo de arquitectura dirigida por eventos, puntualmente una implementación basada en el modelo de actores, lo anterior con el fin de poder soportar alta concurrencia.

El flujo de trabajo del motor de emparejamiento arranca cuando el motor recibe un evento de la cola de mensajería que srive como columna vertebral de Tianguix, una vez el el evento llega, comienza a ser procesado por un conjunto de Actores que tienen una única responsabilidad:

* Actor - Administrador de órdenes: recibir la orden, almacenarla y generar un evento de “compra guardada” o “venta guardada”
* Actor - Comprador: recibe una “compra guardada” y obtiene las ventas candidatas a satisfacer la compra, generando un evento con las ofertas de venta obtenidas
* Actor - Vendedor: recibe una “venta guardada” y obtiene las ordenes de compra que pueden satisfacer esa solicitud de venta, generando un evento con las compras candidatas
* Actor - Emparejador: recibe la orden inicial y los candidatos que pueden satisfacer la orden, si existe un match, genera un evento de match para que sea notificado
* Actor - Notificador: recibe eventos de match, para comunicarlos a la cola de mensaría con el fin de que el componente encargado de comunicarse con el servidor de mensajería envía la petición de notificación

## Vista de información
![](https://raw.githubusercontent.com/arti4109-arquitectura-de-software/g1-reto1-2020-01-mati-g1/master/docs/actividades_emparejador.svg)

El diagrama de actividades anterior describe en profundidad cuál sería el flujo de comunicación entre los actores que se propusieron en el diagrama de componentes del Motor de Emparejamiento, con el fin de aclarar dudas relacionadas la implementación del motor
