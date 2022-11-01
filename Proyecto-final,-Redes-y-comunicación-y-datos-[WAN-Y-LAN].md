## **Introducción**
En la actualidad, es imposible pasar por alto el uso de las redes de comunicación de datos para compartir información. Estas redes funcionan gracias a conjuntos de estudios que han buscado, durante las últimas décadas, optimizar la forma en que nos comunicamos a distancia, y día a día evolucionan con rapidez. Al principio, estas redes funcionaban para comunicar dispositivos separados por una corta distancia, por lo que las capacidades de estas redes eran muy limitadas; luego, con el imparable crecimiento y la inminente evolución de estas redes, la comunicación por medios digitales se volvió parte del día a día de las personas. La internet que conocemos está compuesta por gran cantidad de redes locales, que a su vez forman parte de redes de área amplia, pues la internet no es nada más que la unión más extensa de redes de comunicación de datos.
Durante la elaboración de este proyecto, se expondrán las prácticas de configuración de redes de tipo LAN y WAN más comunes, además, se simulará la comunicación de estas redes mediante diferentes servicios. Al finalizar, se espera lograr la comunicación de todas las redes de área local con los servidores de red, DNS y DHCP; para esto, será necesaria una configuración minuciosa en cada una de las redes, pues es necesario configurar la comunicación con redes externas. Se recordarán los conceptos relacionados con redes de área local y área amplia, y por medio del software Cisco Packet Tracer, se construirá una red extensa constituida por tres redes de área local y una red de servidores, con el fin de realizar tareas de configuración, análisis de protocolos y conectividad entre dispositivos. Tambien se realizara un subneteo para subdividir la gran red en redes mas pequeñas que actuen individualmente a pesar de seguir perteneciendo a la red principal.

## **Red**

![Red](https://github.com/mvntillv/networking-finalproject/blob/main/media/RedTrabajoFinal.png)

### **Tipo de red:**
Esta red es LAN/WAN, lo que significa que tiene tanto una red de area amplia como red de area local, pues está hecha para poner en práctica técnicas de segmentación de red a través de la creación de VLAN's y el subneteo de red en una LAN, así mismo como la comunicación de datos en un servicio web usando socket TCP, la gestión dinámica de direcciones IP basado en DHCP y el espacio de nombres de dominio basado en DNS. Las redes de área local (LAN), son redes de propiedad privada que operan dentro de un solo edificio, como una casa, oficina o empresa. Las redes LAN se utilizan ampliamente para conectar computadoras personales y otros dispositivos con el fin de compartir recursos e intercambiar información. Mientras que las redes de area amplia (WAN), son redes que interconecta redes menores (como las LAN), incluso si sus miembros no están en la misma localización geográfica. **[1]**.

### **Hardware de red:**
Esta red simulada está compuesta por tres tipos de elementos de red distintos:
1. Router 2811 with IOS15:
Estos son los dispositivos físicos que los proveedores de servicios de internet distribuyen para que el usuario final pueda conectarse a la red de internet por cable o xDSL. El router 2811 admite un módulo de red mejorado (NME) simple, cuatro tarjetas de interfaz WAN de alta velocidad simples o dos dobles (HWIC), dos AIM, dos módulos de datos de voz en paquete (PVDM), dos conexiones Fast Ethernet y 24 puertos de salida de alimentación telefónica IP.

![Router](https://github.com/mvntillv/networking-lab3/blob/main/Media/0.1.%20Router.png)

2. Switch 2960 with IOS15:
Un switch es un dispositivo de interconexión usado para conectar equipos en una red de área local (LAN); este dispositivo sigue el estándar Ethernet (IEEE 802.3).
Algunas de las características que incluye el switch utilizado son:
* Gestión de VLAN
* Monitorización de puertos (Port Mirroring)
* Agregación de enlaces (Link Aggregation/Port Trunking)
* Seguridad IEEE 802.1X
* Control de bucles: Spanning Tree

![Switch](https://github.com/mvntillv/networking-lab3/blob/main/Media/0.2.%20Switch.png)

3. Dispositivo personal: Es común encontrar multiples dispositivos personales conectados a la red, pueden ser computadores, smartphones, tabletas o laptops, todos estos estarán en diferentes redes locales dentro de la red amplia, conectados a switch's o multilayer switch's.

![CLIENTS](https://github.com/mvntillv/networking-finalproject/blob/main/media/clients.png)

4. Server-PT:
Un Server-PT en packet tracer puede ser configurado en distintos tipos de servidores, en este caso usaremos un servidor HTTP.
Un servidor HTTP en packet tracer podra guardar, procesar y entregar paginas web a clientes conectados a la red.

![SERVER](https://github.com/mvntillv/networking-finalproject/blob/main/media/server-pt.png)

5. Multilayer switch 3650 24PS:
Un switch multicapa (multilayer switch) es un dispositivo que integra funciones de conmutación y enrutamiento basado en hardware dentro de una misma plataforma. Un switch multicapa realiza, a una trama y un paquete, lo que hacen los switches y routers tradicionales.

![MULTILAYER SWITCH](https://github.com/mvntillv/networking-finalproject/blob/main/media/multilayerswitch.png)

6. Lightweight acces point 3702i:
Lightweight acces point protocol (LWAPP) es el nombre del protocolo que controla multiples puntos de acceso wi-fi inalambricos al mismo tiempo. Esto puede reducir el tiempo gastado en configurar y monitorear una red de gran tamaño.

![LWAP](https://github.com/mvntillv/networking-finalproject/blob/main/media/lightweightaccespoint.png)


### **Modelo:**
El modelo presente en la red simulada es el modelo OSI, en este modelo existen conjuntos de protocolos que controlan la comunicación entre los dispositivos de la red. Este modelo divide el proceso de comunicación de datos en 7 capas abstractas, cada una con una función específica.
* La capa 7 es responsable de los protocolos y la manipulación de datos de los que depende un software para presentar datos significativos al usuario.
* La capa 6 está encargada de la traducción, el cifrado y la compresión de los datos, lo que hace que los datos se preparen para su consumo por las aplicaciones.
* La capa 5 es la responsable de la apertura y cierre de comunicaciones entre dos dispositivos, se asegura de que la sesión permanezca abierta hasta que se transfieran todos los datos, y así mismo que se cierre a tiempo para no desperdiciar recursos.
* La capa 4 es la responsable de las comunicaciones de extremo a extremo entre dos dispositivos y así mismo es también la responsable del control de flujo y del control de errores entre redes.
* La capa 3 es la responsable de posibilitar la transferencia y comunicación de datos entre dispositivos pertenecientes a redes diferentes.
* La capa 2 es la responsable de posibilitar la transferencia y comunicación de datos entre dispositivos pertenecientes a una misma red.
* La capa 1 es la capa física, que contiene todos los componentes físicos necesarios para crear datos y establecer una comunicación.

### **Protocolos:**
* Ethernet: Es una tecnología que nació hace varias décadas y que vincula software o hardware entre sí, mediante cables de redes LAN. De esta manera ethernet permite el intercambio de datos entre terminales.
* ARP: El primer protocolo a nivel de red es el ARP (Address Resolution Protocol, Protocolo de resolución de direcciones). ARP convierte dinámicamente las direcciones de internet en las direcciones de hardware exclusivas de las redes de área local.
* PPP: El protocolo punto a punto admite la transmisión de paquetes de red a través de un enlace serial punto a punto mediante la especificación de mecanismos de tramas para encapsular protocolos de red.
* PPPoE: Es un protocolo de capa de enlace que encapsula tramas de PPP en tramas Ethernet. PPPoE permite que varios hosts en una Ethernet se conecten a un servidor de acceso remoto de banda ancha.
* IPv4: El protocolo de internet usa direcciones de cuatro octetos separados por un punto, dando un total de 32 bits, cada octeto con un número del 0 al 255. Ejemplo: 190.37.40.12.
* VTP: El protocolo VTP permite centralizar y simplificar la administración en un dominio de VLAN's, reduciendo la necesidad de configurar la misma VLAN en todos los nodos.
* STP: La función del protocolo STP es la de gestionar la presencia de bucles debido a la existencia de enlaces redundantes. El protocolo permite a los dispositivos de interconexión activar o desactivar automáticamente los enlaces de conexión, de forma que se garantice la eliminación de bucles.
* HTTP: Es un protocolo el cual nos permite realizar una petición de datos y recursos, como pueden ser documentos HTML. Es la base de cualquier intercambio de datos en la Web, y un protocolo de estructura cliente-servidor.
* TCP: El Protocolo TCP o Transfer Control Protocol consiste en un acuerdo estandarizado sobre el que se realiza la transmisión de datos entre los participantes de una red informática. Osea que el protocolo se emplea para crear conexiones entre sí, de forma que se pueda garantizar el flujo de datos entre las partes asegurándose que los datos lleguen a su destino en el mismo orden que se transfirieron y sin errores.
* DHCP: El protocolo DHCP es un protocolo de red que utiliza una arquitectura cliente-servidor. Este protocolo se encarga de asignar de manera dinámica y automática una dirección IP, como lo seria una dirección IP privada desde el router hacia los equipos de la red local.
* DNS: El DNS es un protocolo que permite a los usuarios utilizar nombres en vez de tener que recordar direcciones IP numéricas.

## **Proceso de configuración**

1. En primer lugar se configuro el router principal. Por RIP version 2 se configuraron todos los seriales y todas las interfaces de fast Ethernet

![ROUTER PRINCIPAL](https://github.com/mvntillv/networking-finalproject/blob/main/media/ConfigRouterprincipal.png)

2. Se configuro el servidor web HTTP:

![WEB SERVER](https://github.com/mvntillv/networking-finalproject/blob/main/media/configwebservr.png)
![WEB SERVER](https://github.com/mvntillv/networking-finalproject/blob/main/media/configwebservr2.png)
![WEB SERVER](https://github.com/mvntillv/networking-finalproject/blob/main/media/configwebservr3.png)

3. Se configuro el servidor DNS:

![DNS SERVER](https://github.com/mvntillv/networking-finalproject/blob/main/media/configdnsserver.png)
![DNS SERVER](https://github.com/mvntillv/networking-finalproject/blob/main/media/configdnsserver2.png)
![DNS SERVER](https://github.com/mvntillv/networking-finalproject/blob/main/media/configdnsserver3.png)

3. Se configuro un servidor DHCP para dar en la red campus una IP dinámica a todos los computadores en las VLANS correspondientes:

![CAMPUS SERVER](https://github.com/mvntillv/networking-finalproject/blob/main/media/configcampusserver.png)
![CAMPUS SERVER](https://github.com/mvntillv/networking-finalproject/blob/main/media/configcampusserver2.png)

- Esta es la configuración de un computador del campus, y todos los demás están igualmente programados con una VLAN que tenga DHCP automático, dejando así a la red "campus" completamente funcional:
![CAMPUS SERVER](https://github.com/mvntillv/networking-finalproject/blob/main/media/configcampusserver3.png)

4. Después se desarrollo la red de "oficina", se conectaron todos los dispositivos personales (smartphones, tabletas y laptops) correctamente a un accespoint y este a un multilayer switch, después se configuro un wireless LAN controller con un computador, estos 2 también conectados al multilayer switch. Todo esto conectado al campus server, un servidor DHCP:

![CAMPUS SERVER](https://github.com/mvntillv/networking-finalproject/blob/main/media/configoficeserver.png)
![CAMPUS SERVER](https://github.com/mvntillv/networking-finalproject/blob/main/media/configoficeserver2.png)
![CAMPUS SERVER](https://github.com/mvntillv/networking-finalproject/blob/main/media/configoficeserver3.png)
![CAMPUS SERVER](https://github.com/mvntillv/networking-finalproject/blob/main/media/configoficeserver4.png)

## **Análisis de resultados**
El proyecto se realizo con éxito, y con todo funcionando, lo que significa que todos los flujos de datos son realizados sin problemas.
Para comprobar esto se experimento con el proyecto para analizar el flujo de datos: 
 -Primero hay una solicitud DNS y luego la HTTP para acceder a las paginas web.
 -Para el IOT que primero hay una solicitud TCP que se responde con una HTTP de parte del home gateway, y luego al iniciar sesión el servidor IOT envía 
  constantemente solicitudes IOT TCP para poder visualizar los dispositivos IOT en la interfaz gráfica.
 -Para la parte del script solo hay dos solicitudes TCP, una del cliente y otra del server, en las imagenes a continuacion se pueden ver los sockets.

###  IOT Smart Home HTTP PDU:
![RESULTADOS](https://github.com/mvntillv/networking-finalproject/blob/main/Pruebas%20de%20conectividad/IOT%20Smart%20Home%20HTTP%20PDU.png)

### IOT Smart Home IoT TCP PDU:
![RESULTADOS](https://github.com/mvntillv/networking-finalproject/blob/main/Pruebas%20de%20conectividad/IOT%20Smart%20Home%20IoT%20TCP%20PDU.png)

### IOT Smart Home:
![RESULTADOS](https://github.com/mvntillv/networking-finalproject/blob/main/Pruebas%20de%20conectividad/IOT%20Smart%20Home.png)

### SCRIPT Campus TCP PDU:
![RESULTADOS](https://github.com/mvntillv/networking-finalproject/blob/main/Pruebas%20de%20conectividad/SCRIPT%20Campus%20TCP%20PDU.png)

### SCRIPT Campus TCP:
![RESULTADOS](https://github.com/mvntillv/networking-finalproject/blob/main/Pruebas%20de%20conectividad/SCRIPT%20Campus%20TCP.png)

### SCRIPT Campus:
![RESULTADOS](https://github.com/mvntillv/networking-finalproject/blob/main/Pruebas%20de%20conectividad/SCRIPT%20Campus.png)

### WEB Campus DNS PDU:
![RESULTADOS](https://github.com/mvntillv/networking-finalproject/blob/main/Pruebas%20de%20conectividad/WEB%20Campus%20DNS%20PDU.png)

### WEB Campus HTTP PDU:
![RESULTADOS](https://github.com/mvntillv/networking-finalproject/blob/main/Pruebas%20de%20conectividad/WEB%20Campus%20HTTP%20PDU.png)

### WEB Campus:
![RESULTADOS](https://github.com/mvntillv/networking-finalproject/blob/main/Pruebas%20de%20conectividad/WEB%20Campus.png)

### WEB Office DNS PDU:
![RESULTADOS](https://github.com/mvntillv/networking-finalproject/blob/main/Pruebas%20de%20conectividad/WEB%20Office%20DNS%20PDU.png)

### WEB Office HTTP PDU:
![RESULTADOS](https://github.com/mvntillv/networking-finalproject/blob/main/Pruebas%20de%20conectividad/WEB%20Office%20HTTP%20PDU.png)

### WEB Office:
![RESULTADOS](https://github.com/mvntillv/networking-finalproject/blob/main/Pruebas%20de%20conectividad/WEB%20Office.png)

### WEB Smart Home DNS PDU:
![RESULTADOS](https://github.com/mvntillv/networking-finalproject/blob/main/Pruebas%20de%20conectividad/WEB%20Smart%20Home%20DNS%20PDU.png)

### WEB Smart Home HTTP PDU:
![RESULTADOS](https://github.com/mvntillv/networking-finalproject/blob/main/Pruebas%20de%20conectividad/WEB%20Smart%20Home%20HTTP%20PDU.png)

### WEB Smart Home:
![RESULTADOS](https://github.com/mvntillv/networking-finalproject/blob/main/Pruebas%20de%20conectividad/WEB%20Smart%20Home.png)


## **Conclusiones**
Es posible segmentar nuestra red atendiendo a demandas personales o corporativas. Para este proceso, primero es necesario determinar una división de red por medio de la técnica de subneteo, con el fin de disponer de subredes con capacidad para 254 host. Luego se aplica la configuración de dispositivos intermedios, que funcionarán para la creación de estas divisiones por medio de VLAN's. El switch es el dispositivo con la capacidad de segmentar nuestra red por medio de VLAN's; para este proceso, es necesaria la configuración de estos dispositivos y la posterior creación y configuración de VLAN's mediante comandos.
Durante la elaboración de la práctica, toda la configuración fue aplicada de manera correcta, por lo cuál no surgió ningún problema al momento de hacer pruebas de conexión. Por último, tomando en cuenta las pruebas de conexión, fue posible simular y analizar el tráfico generado dentro de la LAN al diagnosticar la conectividad entre PCs y estos con su puerta de enlace (gateway), para determinar finalmente que no hay ningún error de conectividad presente. 

## **Referencias**

[1] Tanenbaum, A. S. & Wetherall, D. J. (2012). Redes de computadoras. Quinta edición. Pearson.