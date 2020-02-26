Aquí se plasman los modelos que definen la arquitectura propuesta.
## Contexto
![Context](https://raw.githubusercontent.com/arti4109-arquitectura-de-software/g1-reto1-2020-01-mati-g1/master/diagrmas/context.svg)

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


## Vista Funcional

![Components diagram loop 1](https://raw.githubusercontent.com/arti4109-arquitectura-de-software/g1-reto1-2020-01-mati-g1/master/diagrmas/COMPONENTS_I1.svg)

Aplicando una arquitectura orientada a eventos, en el diagrama se puede identificar como componente principal un bus de eventos encargado de recibir los hechos ocurridos sobre una orden de compra/venta y notificarle a los componentes interesados para que realicen el procesamiento que les compete. 

El emparejador se suscribe a los eventos de ingreso y cancelación de órdenes y encargara de ejecutar el algoritmo de emparejamiento configurado. 

El notificador se encarga de generar la notificación y enviársela a un sistema especializado en el envío de mensajería a clientes finales. 

El receptor de ordenes se encarga de generar un identificador que hace las veces de turno para la orden que se va a crear, una vez reciba la orden con el turno asignado este crea un evento en la cola de mensajería con la nueva orden.

EL servidor de mensajería es un componente externo a Tianguix y se encarga de enviar la notificación al cliente final

## Vista Despligue
![Deployment diagram](https://raw.githubusercontent.com/arti4109-arquitectura-de-software/g1-reto1-2020-01-mati-g1/master/diagrmas/DEPLOYMENT_I1.svg)

En el diagrama se puede observar el despliegue de los componentes descritos en el diagrama de componentes.

El receptor de ordenes, el motor de analítica, la cola de mensajería y el notificador están desplegados en maquinas independientes.

El emparejador, la base de datos se encuentran desplegadas en la misma maquina con el fin de reducir latencia en la comunicación de los componentes al no tener que hacer saltos de red.

## Vista Concurrencia
### Diagrama de despliegue
![Concurrency diagram](https://raw.githubusercontent.com/arti4109-arquitectura-de-software/g1-reto1-2020-01-mati-g1/master/diagrmas/concurrency_I1.svg)

En el diagrama se puede observar el comportamiento de ejecución de los componentes.

El motor de analítica, receptor de ordenes, emparejador y notificador, se plantean que corran entre 1 o 3 procesos con el fin de tener la capacidad todo el volumen de carga acordada.

La cola de mensajería y base de datos se ejecutan en un único proceso para cada una, para mantener la consistencia de los datos.
### Diagrama de estado
![](https://raw.githubusercontent.com/arti4109-arquitectura-de-software/g1-reto1-2020-01-mati-g1/master/diagrmas/estados_I1.svg)

Una orden de compra o venta en Tianguix, pasaría por tres estados: Recibida, Almacenada y Emparejada. La transición en el primer cambio de estado (recibida-almacenada) hace referencia al proceso de recepción de la orden por parte del sistema, y la transición al último estado (almacenada-emparejada) corresponde al momento final cuando la orden ha sido emparejada.
