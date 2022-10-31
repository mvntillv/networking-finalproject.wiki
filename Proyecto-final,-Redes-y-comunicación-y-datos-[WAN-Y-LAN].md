## **Introducción**
En la actualidad, es imposible pasar por alto el uso de las redes de comunicación de datos para compartir información. Estas redes funcionan gracias a conjuntos de estudios que han buscado, durante las últimas décadas, optimizar la forma en que nos comunicamos a distancia, y día a día evolucionan con rapidez. Al principio, estas redes funcionaban para comunicar dispositivos separados por una corta distancia, por lo que las capacidades de estas redes eran muy limitadas; luego, con el imparable crecimiento y la inminente evolución de estas redes, la comunicación por medios digitales se volvió parte del día a día de las personas. La internet que conocemos está compuesta por gran cantidad de redes locales, que a su vez forman parte de redes de área amplia, pues la internet no es nada más que la unión más extensa de redes de comunicación de datos.
Durante la elaboración de este proyecto, se expondrán las prácticas de configuración de redes de tipo LAN y WAN más comunes, además, se simulará la comunicación de estas redes mediante diferentes servicios. Al finalizar, se espera lograr la comunicación de todas las redes de área local con los servidores de red, DNS y DHCP; para esto, será necesaria una configuración minuciosa en cada una de las redes, pues es necesario configurar la comunicación con redes externas. Se recordarán los conceptos relacionados con redes de área local y área amplia, y por medio del software Cisco Packet Tracer, se construirá una red extensa constituida por tres redes de área local y una red de servidores, con el fin de realizar tareas de configuración, análisis de protocolos y conectividad entre dispositivos.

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

1. En primer lugar se recreó la topología lógica de la red haciendo uso del software Cisco Packet Tracer, además, se ha realizado el cableado estructurado siguiendo este recorrido: PC X - Jack X 1 - MainPatchPannel X - PatchPannelInterconexionA X - PatchPannelInterconexion B X - Switch; El primero es un patch pannel general, donde están conectadas todas las doce computadoras; el segundo es el patch pannel de interconexion de subred, donde están conectadas todas las computadoras pertenecientes a una misma subred; por último, hay un patch pannel de interconexión física, donde están conectadas las computadoras personales que se enlazan a un único switch. Se usaron cuatro Switch Cisco Serie 2960, un Router Cisco 2811 y doce computadoras personales; todos estos elementos fueron expuestos con anterioridad.

![SalaDeRed](https://github.com/mvntillv/networking-lab3/blob/main/Media/1.1.%20Sala%20de%20redes.png)

![Cableado](https://github.com/mvntillv/networking-lab3/blob/main/Media/1.2.%20Cableado%20estructurado.png)

![Topología](https://github.com/mvntillv/networking-lab3/blob/main/Media/1.3.%20Topolog%C3%ADa%20de%20red.png)

2. El espacio de direcciones IPv4 del que se dispone es 190.37.0.0/16. Para esta red, el propósito es dividir el espacio de direcciones para conseguir redes con una capacidad de 254 clientes, entonces, se procede con la técnica de subneteo:
Primero determinamos el número de clientes (254) y lo convertimos a binario (11111110); luego, reservamos los bits de máscara de subred y deteminamos el valor de incremento. Para esto, tomamos nuestra máscara de subred inicial (11111111.11111111.00000000.00000000), y luego, tomando en cuenta que se necesitan 8 bits para la cantidad de clientes necesaria, se obtiene la nueva máscara de subred sumando esa misma cantidad de bits a la máscara anterior (11111111.11111111.11111111.00000000); Por último, el número de incremento se da por la posición del último bit, que en este caso es el número uno del tercer octeto, es decir, cada subred disponible tiene esta forma:

* 190.37.0.0-255
* 190.37.1.0-255
* 190.37.2.0-255
* 190.37.3.0-255
* ...
* 190.37.255.0-255

Con esto se determina que aplicando la técnica de subneteo, con estos requerimientos y este espacio de direcciones, se obtiene un total de 256 subredes, cada una con 256 direcciones, de las cuales 254 están destinadas a host y el aumento se da en uno por uno sobre el tercer octeto, desde 0 hasta 255.
Sin embargo, para esta red de área local son necesarias únicamente 5 subredes, por lo que hay un total de 251 redes sin usar. Los espacios de direcciones elegidos son:

* VLAN 99 (Nativa): 190.37.99.0-255
* VLAN 20 (Estudiantes): 190.37.20.0-255
* VLAN 35 (Biblioteca): 190.37.35.0-255
* VLAN 40 (Cuerpo docente/personal): 190.37.40.0-255
* VLAN 55 (Servicio técnico): 190.37.55.0-255

3. Tomando en cuenta este planteamiento, se construye la tabla de direccionamiento de la topología de nuestra red de área local:

![Tabla](https://github.com/mvntillv/networking-lab3/blob/main/Media/3.%20Tabla%20de%20direcciones.png)

4. Seguido a esto se realizó la configuración básica de los switches y el router. Además, se asignaron manualmente direcciones IP, máscaras de subred y puertas de acceso a cada interfaz de red Ethernet de las computadoras personales, dada la configuración previamente tabulada. Para la configuración de los dispositivos intermedios, se configuró el hostname, las contraseñas de consola, enable y telnet, que fue configurada como "cisco", también un mensaje de inicio. Esta configuración se guardó como configuración de inicio en todos los dispositivos.
En el caso de los switches, se crea una VLAN nativa con su respectiva dirección IP, máscara de subred y puerta de acceso, que actuará posteriormente como enlaces troncales para la comunicación de mismas VLAN's en distintos dispositivos intermedios. Para esto se accede al CLI de cada switch, y se aplica:

![Switch Init Config](https://github.com/mvntillv/networking-lab3/blob/main/Media/4.1.%20Configuraci%C3%B3n%20Switch.png)

En el caso del router, la configuración aplicada fue superficial, ya que posteriormente se continúa el proceso configuración de este dispositivo.

![Router Init Config](https://github.com/mvntillv/networking-lab3/blob/main/Media/4.2.%20Configuraci%C3%B3n%20Router.png)

Por último, para la configuración de las NIC de las computadoras personales, basta con entrar a la pestaña Desktop en el PC y luego ingresar a IP Configuration, donde podremos realizar la configuración de la siguiente manera:

![Config IP](https://github.com/mvntillv/networking-lab3/blob/main/Media/4.3.%20Configuraci%C3%B3n%20NIC.png)

5. Para averiguar si las interfaces de red Ethernet de las computadoras personales están bien configuradas, es necesario ingresar a la interfaz de línea de comandos de cada computadora, para luego aplicar el comando "ipconfig", donde se obtiene la información necesaria para comparar la configuración realizada con la tabla de referencia.

![IP1](https://github.com/mvntillv/networking-lab3/blob/main/Media/5.1.%20PC1.png)

![IP2](https://github.com/mvntillv/networking-lab3/blob/main/Media/5.2.%20PC2.png)

![IP3](https://github.com/mvntillv/networking-lab3/blob/main/Media/5.3.%20PC3.png)

![IP4](https://github.com/mvntillv/networking-lab3/blob/main/Media/5.4.%20PC4.png)

![IP5](https://github.com/mvntillv/networking-lab3/blob/main/Media/5.5.%20PC5.png)

![IP6](https://github.com/mvntillv/networking-lab3/blob/main/Media/5.6.%20PC6.png)

![IP7](https://github.com/mvntillv/networking-lab3/blob/main/Media/5.7.%20PC7.png)

![IP8](https://github.com/mvntillv/networking-lab3/blob/main/Media/5.8.%20PC8.png)

![IP9](https://github.com/mvntillv/networking-lab3/blob/main/Media/5.9.%20PC9.png)

![IP10](https://github.com/mvntillv/networking-lab3/blob/main/Media/5.10.%20PC10.png)

![IP11](https://github.com/mvntillv/networking-lab3/blob/main/Media/5.11.%20PC11.png)

![IP12](https://github.com/mvntillv/networking-lab3/blob/main/Media/5.12.%20PC12.png)

6. Se procede con la creación de las VLAN's, teniendo en cuenta la tabla de referencia.

![TablaVLAN](https://github.com/mvntillv/networking-lab3/blob/main/Media/6.0.%20Tabla%20de%20VLANs.png)

Para esto, entramos a la CLI del switch que queremos configurar, e ingresamos los comandos para crear las VLAN's, luego, para asignar los puertos del switch a cada VLAN y configurarlos, y por último, para asignar las direcciones IP a las VLAN's de cada switch:

![CreacionVLAN](https://github.com/mvntillv/networking-lab3/blob/main/Media/6.1.%20Creaci%C3%B3n%20de%20VLANs.png)

![ConfigVLAN](https://github.com/mvntillv/networking-lab3/blob/main/Media/6.2.%20Configuraci%C3%B3n%20de%20VLANs.png)

Este proceso se repite con todos los switches.

7. Para verificar que se han creado las VLAN, desde la misma CLI ingresamos el comando "show ip interface vlan X", donde X es el número de la VLAN que se desea comprobar; así obtuvimos la información necesaria para comprobar que las VLAN estaban activas y bien configuradas:

![VLAN99](https://github.com/mvntillv/networking-lab3/blob/main/Media/7.1.%20Verificaci%C3%B3n%20VLAN%2099.png)

![VLAN35Y20](https://github.com/mvntillv/networking-lab3/blob/main/Media/7.2.%20Verificaci%C3%B3n%20VLAN%2035%20y%2020.png)

![VLAN40Y55](https://github.com/mvntillv/networking-lab3/blob/main/Media/7.3.%20Verificaci%C3%B3n%20VLAN%2040%20y%2055.png)

Este proceso de verificación debe repetirse con todos los switches en donde fue creada una VLAN; nos encontramos con que cada VLAN está configurada correctamente y activa.

8. En este punto, es necesario configurar la interfaz Ethernet f0/0 del router para permitir la comunicación inter VLAN. Para esto, es necesaria la creación de cinco interfaces, cada una asociada a una respectiva VLAN, donde posteriormente se configura el protocolo IEEE 802.1q, que permite el truncamiento entre switches; esto se hace en cada una de estas interfaces para permitir la comunicación, de esta manera:

![ConfiguracionDelRouter](https://github.com/mvntillv/networking-lab3/blob/main/Media/8.1.%20Configuraci%C3%B3n%20Router.png)

9. En este punto se puede intentar conectividad de tres maneras: Con un dispositivo perteneciente a la misma VLAN, con un dispositivo perteneciente a una VLAN distinta y con la puerta de acceso. Para esto, ingresamos al Command Prompt de la computadora personal desde la que queremos hacer la prueba de conexión e ingresamos el comando "ping X", donde X es la dirección IPv4 del receptor de la señal. Al hacerlo, nos encontramos con el siguiente escenario:

![Ping](https://github.com/mvntillv/networking-lab3/blob/main/Media/9.1.%20Conectividad.png)

Como se puede ver, se ha logrado la conexión y el envío de unidades de datos entre dispositivos pertenecientes a una misma VLAN, también entre dispositivos pertenecientes a una distinta VLAN y por último, con cada puerta de acceso.

10. Debido a que hasta el momento toda la configuración se ha realizado de forma correcta, es posible intentar ingresar a la línea de comandos de un dispositivo intermedio desde una computadora personal. Para esto, se ingresa al Command Prompt y se aplica el comando "telnet X", donde X es la dirección IPv4 del dispositivo al que buscamos acceder.

![Telnet](https://github.com/mvntillv/networking-lab3/blob/main/Media/10.1.%20Telnet.png)

Al hacer la prueba de acceso con todos los dispositivos intermedios, fue posible acceder a todos los dispositivos, pues como se ha mencionado, las configuraciones fueron aplicadas de forma correcta y no ha sido necesario solucionar un error.

11. Pruebas de conexión:
* Computadora perteneciente a una misma VLAN: En este escenario, vemos como en un primer momento hay una solicitud ARP para determinar la dirección física destino, ya obtenida esta dirección, se usa para el envió de la unidad de datos, donde se logra una comunicación efectiva.

![SimSameVLANarp](https://github.com/mvntillv/networking-lab3/blob/main/Media/11.1.%20Misma%20VLAN.png)

![SimSameVLANicmp](https://github.com/mvntillv/networking-lab3/blob/main/Media/11.2.%20Misma%20VLAN.png)

![SameVLANpdu](https://github.com/mvntillv/networking-lab3/blob/main/Media/11.3.%20Misma%20VLAN%20PDU%20Info.png)

* Computadora perteneciente a una distinta VLAN:

![SimOVLAN](https://github.com/mvntillv/networking-lab3/blob/main/Media/11.4.%20Distinta%20VLAN.png)

![SimOVLANpdu](https://github.com/mvntillv/networking-lab3/blob/main/Media/11.5.%20Distinta%20VLAN%20PDU%20Info.png)

* Computadora a router:

![Sim PC R](https://github.com/mvntillv/networking-lab3/blob/main/Media/11.8.%20PC%20to%20Router.png)

![Sim PC R pdu](https://github.com/mvntillv/networking-lab3/blob/main/Media/11.8.%20PC%20to%20Router%20PDU%20Info.png)

* Computadora a switch:

![Sim PC SW](https://github.com/mvntillv/networking-lab3/blob/main/Media/11.6.%20PC%20to%20Switch.png)

![Sim PC SW pdu](https://github.com/mvntillv/networking-lab3/blob/main/Media/11.7.%20PC%20to%20Switch%20PDU%20Info.png)

* Ping a la puerta de acceso:

![GatewayPing](https://github.com/mvntillv/networking-lab3/blob/main/Media/11.9.%20Ping%20to%20gateway.png)

En las pruebas de red nos encontramos con el escenario esperado: Se ha conseguido establecer conexión entre todos los dispositivos de una misma VLAN, todos los dispositivos pertenecientes a una distinta VLAN y por último, con cada puerta de acceso.

## **Conclusiones**
Es posible segmentar nuestra red atendiendo a demandas personales o corporativas. Para este proceso, primero es necesario determinar una división de red por medio de la técnica de subneteo, con el fin de disponer de subredes con capacidad para 254 host. Luego se aplica la configuración de dispositivos intermedios, que funcionarán para la creación de estas divisiones por medio de VLAN's. El switch es el dispositivo con la capacidad de segmentar nuestra red por medio de VLAN's; para este proceso, es necesaria la configuración de estos dispositivos y la posterior creación y configuración de VLAN's mediante comandos.
Durante la elaboración de la práctica, toda la configuración fue aplicada de manera correcta, por lo cuál no surgió ningún problema al momento de hacer pruebas de conexión. Por último, tomando en cuenta las pruebas de conexión, fue posible simular y analizar el tráfico generado dentro de la LAN al diagnosticar la conectividad entre PCs y estos con su puerta de enlace (gateway), para determinar finalmente que no hay ningún error de conectividad presente. 

## **Referencias**

[1] Tanenbaum, A. S. & Wetherall, D. J. (2012). Redes de computadoras. Quinta edición. Pearson.