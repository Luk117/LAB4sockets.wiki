a)Realice  una  revisión  de  los  conceptos  principales  asociados  a  los  siguientes  temas:  Modelo  Cliente-Servidor, y funcionamiento Ping. 

# Modelo  Cliente-Servidor

El modelo cliente-servidor es una arquitectura que consta de como el nombre lo indica un lado de servidor y otro de cliente que sirven diferentes propósitos, el cliente es un ordenador regular el cual sirve como demandante o el lado que realiza la solicitud/peticiones a el servidor el cual se encarga de recibir la solicitud y atenderla enviando una respuesta, un http o lo que haya solicitado el cliente.

El servidor es donde se encuentran los recursos y aplicaciones, este se encarga del manejo de datos e implementa normalmente algún tipo de seguridad para indicar a que se puede acceder y a que no.

Unos ejemplos que usan este modelo pueden ser la World Wide Web, el servicio de correo electrónico y demás.

Este modelo tiene como ventaja la centralización que hay en el servidor lo cual hace que la información este disponible para los clientes rápidamente, sin embargo si es cierto que requiere un mantenimiento no solo a nivel de software si no también de hardware para poder cumplir con las demandas del trafico, un ejemplo por lo menos en el cas de Windows es que se requiere una versión especifica para servidores que concentre los esfuerzos en cumplir su tarea como servidor, esto por lo general aumenta los costos a diferencia de modelos P2P donde la información esta alojada en muchos dispositivos a la vez. También es mas vulnerable a ataques ya que la información esta centralizada y si alguien intencionalmente tiene uno o varios servidores como objetivo al atacarlos afectara a los usuarios si es que no hay servidores de respaldo.


## PING:

Este verifica la conectividad a otro dispositivo TCP/ip enviando solicitudes ICMP (Internet Control Message Protocol). Despues de hacer esto se muestra que respuesta se obtuvo del ping por eso este es util para hacer pruebas de conexion para verifica la comunicacion entre dispositivos

Si hago la prueba con la ip de dispositivo que este conectado y activo si hay una conexion entre el emisor y receptor el CMD mostrara que los paquetes fueron recibidos y da algunos detalles sobre los tiempos para asi reconocer o descartar errores

![image](https://user-images.githubusercontent.com/78616272/157937577-364c4479-d285-46d6-954c-70b749aa963a.png)

En caso de fallos puede reportar perdida de paquetes o no reconocer del todo la ip a la que se le haga ping si ve que no existe.

Si ponemos el comando ping y un parametro no valido nos dara que opciones tenemos y sus funciones

![image](https://user-images.githubusercontent.com/78616272/157941018-f7ac2b27-25a7-4f88-8cdf-b519b8f3a62f.png)

 


b)Elabore  una  breve  descripción  de  la  funcionalidad  y  utilidad  de  socket  TCP  y  UDP.  



# Socket  TCP  y  UDP

A la hora de comunicar dos host por medio de las correspondientes IP es necesario un socket TCP o UDP. La comunicacion va por medio de la capa de transporte al tener una comunicacion de puero a puerto.

Un socket sirve para que estos intercabien informacion en la red local o internet, el socket se abre y dependiendo de los procesos xse usa el prootocolo TCP o UDP

## TCP

El TCP es orientado a la conexion, antes de intercambiar informacion establece una comunicacion garantizando que haya transimision sin errores, este se encarga de reenviar los datos nuevamente en caso de que el receptor no los reciba a tiempo o esten afectados, asegurandose que lleguen en orden.

![image](https://user-images.githubusercontent.com/78616272/170846757-50412071-8368-485a-a63c-23682f67c5a9.png)

## UDP

El UDP en cambio no se orienta a la conexion previa sino que envia todo directamente. No garantiza la transmision sin errores o el orden correcto aunque normalmente lo hara. Lo que si garantiza es una velocidad mayor al saltarse un paso como el de la conexion previa y tener una parte superior pequeña.

## Estructura de un Socket

Un socket, independientemente de si usamos el protocolo TCP o el protocolo UDP, viene definido por los siguientes parámetros:

Protocolo de la capa de transporte utilizado: TCP o UDP

Dirección IP de origen: puede ser una IP pública o privada.

Dirección IP de destino: puede ser una IP pública o privada.

Puerto de origen o local: este puerto suele estar entre los puertos 49152 hasta 65535, son los denominados como puertos dinámicos o privados. Pero no tiene por qué ser así, puede utilizar cualquier puerto de origen, por ejemplo, un servidor web que usa el puerto 443 para las conexiones HTTPS usará el puerto de origen 443 para las conexiones.

Puerto de destino o remoto: este puerto puede ser cualquier puerto, es necesario que el otro proceso o host esté escuchando este puerto.


![image](https://user-images.githubusercontent.com/78616272/170846827-c6f1a373-9c78-4e6a-a681-939fc1715f16.png)


c)Averigüe cómo comunicar dos máquinas virtuales (misma red). 