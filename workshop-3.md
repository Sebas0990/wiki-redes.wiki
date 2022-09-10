 -Sebastian David Rodriguez Cortes -David Galeano Méndez -Camilo Andres Navarro Ortiz

Parte 1
ipconfig: permite obtener datos de la configuración de red TCP/IP.
https://openwebinars.net/blog/20-comandos-de-red-mas-importantes-en-windows/ 
ping: es una herramienta diagnostico que permite hacer verificaciones de estado de un determinado host local o remoto
https://openwebinars.net/blog/20-comandos-de-red-mas-importantes-en-windows/ 
tracert: es una de las  principales herramientas de diagnóstico que determina la ruta tomada a un destino mediante el envío de solicitudes de eco del protocolo ICMP o mensajes ICMPv6 al destino con valores de campo de tiempo de vida (TTL) que se mantienen incrementando.
https://openwebinars.net/blog/20-comandos-de-red-mas-importantes-en-windows/ 
netstat: Muestra las conexiones TCP activas, los puertos en los que la computadora está escuchando, las estadísticas de Ethernet, la tabla de enrutamiento de IP, las estadísticas de IPv4 y las estadísticas de IPv6
https://openwebinars.net/blog/20-comandos-de-red-mas-importantes-en-windows/ 
Pathping: Este comando proporciona información sobre la latencia de red y la pérdida en saltos intermedios entre un origen y un destino. Este comando envía varios mensajes de solicitud de eco a cada enrutador entre un origen y un destino, durante un período de tiempo, y luego calcula los resultados en función de los paquetes devueltos por cada enrutador.
https://openwebinars.net/blog/20-comandos-de-red-mas-importantes-en-windows/ 
telnet: Abrir comunicación con un equipo remoto que ejecuta el servicio del servidor telnet.
https://openwebinars.net/blog/20-comandos-de-red-mas-importantes-en-windows/ 
net: En Windows para realizar tareas administrativas relacionadas con la gestión de la red existen una serie de comandos que todos empiezan por la palabra net. Con estos comandos podemos gestionar usuarios, grupos, recursos compartidos, etc., dentro de una red de grupo de trabajo o de un dominio.
http://ikastaroak.ulhi.net/edu/es/ASIR/ISO/ISO07/es_ASIR_ISO07_Contenidos/ISO07_CONT_R02bis_comandonet.pdf
Route: Manipula tablas de enrutamiento de red. Este comando tiene la capacidad de borrar las tablas de enrutamiento de todas las entradas de puerta de enlace. Además, cuando se usa el comando ADD, se hace una ruta persistente en el arranque de los sistemas.
https://openwebinars.net/blog/20-comandos-de-red-mas-importantes-en-windows/ 
arp: Muestra y modifica las tablas de conversión de direcciones IP en direcciones físicas que utiliza el protocolo de resolución de direcciones ARP.
https://openwebinars.net/blog/20-comandos-de-red-mas-importantes-en-windows/ 
 nbtstat: Muestra las estadísticas del protocolo NetBIOS sobre TCP/IP (NetBT), las tablas de nombres NetBIOS para la computadora local, las computadoras remotas y la caché.
https://openwebinars.net/blog/20-comandos-de-red-mas-importantes-en-windows/ 
netsh: Puedo afirmar que este es uno de los comandos más potentes del sistema en cuestiones de redes.
https://openwebinars.net/blog/20-comandos-de-red-mas-importantes-en-windows/ 
getmac: Como lo dice su nombre, obtiene las direcciones MAC (Media Access Control) que tienen asociadas los adaptadores de red.
https://openwebinars.net/blog/20-comandos-de-red-mas-importantes-en-windows/ 
Parte 2
Es la dirección i.p. de la página a la que se quiere acceder desde ese dispositivo, en el caso de la figura 1, google.com.
Significa que no se obtuvo una respuesta del comando ping después de 1 segundo. 
El significado de los 32 BYTES es el tamaño del “paquete” o la solicitud que fué enviada a la IP que aparece antes de eso, tiempo=3ms, es el tiempo que tardó la solicitud en ser enviada y recibida, mientras tanto, TLL es la cantidad de “saltos” (dispositivos por los que ha pasado la solicitud) que ha dado el paquete.
https://www.xatakamovil.com/conectividad/ping-como-funciona-y-por-que-es-util-para-diagnosticar-problemas-de-red#:~:text=Para%20evitar%20que%20una%20petici%C3%B3n,internet%20hasta%20alcanzar%20su%20destino.

IPs: 192.168.1.1 y 192.168.1.229
Físicas: 00-0c-f1-86-5e-b9 y 00-80-ad-04-4e-29

El direccionamiento dinámico es un método que cuando cambia la red configura las tablas de direccionamiento automáticamente.

https://www.ibm.com/docs/es/i/7.1?topic=methods-dynamic-routing 
Destino de red:un rango de direcciones de Host.
https://sites.google.com/site/cursoenlineaccna1/unidad-3-capa-de-red-osi/3-3-enrutamiento-como-se-manejan-nuestros-paquetes-de-datos/3-3-5-red-de-destino
Máscara de red: Es un grupo de bits que permite dividir una red de ordenadores en una serie de subredes y permite navegar correctamente en la subred.
https://keepcoding.io/blog/que-es-una-mascara-de-red/
Puerta de acceso: puertos abiertos del sistema.
https://www.ionos.es/digitalguide/servidores/herramientas/una-introduccion-a-netstat/
Interfaz: el IPV4.
https://www.fortinet.com/resources/cyberglossary/tcp-ip#:~:text=TCP%20stands%20for%20Transmission%20Control,data%20and%20messages%20over%20networks.
Métrica: Una métrica es un valor que se asigna a una ruta IP para una interfaz de red determinada. Identifica el costo asociado al uso de esa ruta.
https://docs.microsoft.com/es-es/troubleshoot/windows-server/networking/automatic-metric-for-ipv4-routes
 Netstat permite ver información acerca de las conexiones, como lo es su protocolo, la IP, la IP foránea y el estado de esta conexión. La diferencia entre este y -p TCP es que filtra todas las conexiones por protocolo TCP.
	https://www.linuxparty.es/29-internet/8969-20-comandos-netstat-para-administradores-de-redes-linux.html



¿Que significa Traza?
La traza es una captura de todo lo enviado y recibido entre 2 o mas puntos en la red.

¿Que indica el numero de saltos?
La cantidad de saltos es la distancia estimada en saltos a la que se encuentran los 2 extremos de la comunicación.

	¿Que significa el <1 ms en cada salto?
Significa que cada salto detecto un tráfico menor a 1 ms.

	¿Para que se realiza una Traza?
	Para tener una estadística de la latencia de red de los paquetes que vienen desde un host. determinando la ruta a un destino mediande el envio de paquetes de echo

	¿En qué momento es útil utilizar el comando Tracert?
	Cuando queremos detectar posibles problemas en el trafico de datos.


https://www.redeszone.net/tutoriales/internet/que-es-comando-tracert-traceroute/

PARTE 3
VNstat
Uno de los comandos más utilizados y completos de Linux
se puede configurar para correr de forma continua, o diaria
Permite la configuración de interfaz gráfica
Funciona en capa Kernel, bajo consumo de recursos
Almacena la información si requerido, no requiere Admin
PING
Mismo funcionamiento que en Windows
Traceroute
Misma funcionalidad de Tracert en windows
Arp
Modifica y nos da acceso a la tabla ARP, donde se guardan los datos de IP y MAC, estas se deberían mantener igual siempre en la misma conexión, si alguna cambia, algún usuario está usando una VPN o haciéndose pasar por otro
CURL/WGET
Permite hacer peticiones y referencias a comandos de HTTP, HTTPS y TPS (POST, PUT, DELETE, GET, etc.), hasta tal punto que se puede copiar completamente un sitio web hasta el codigo más escondido
Netstat
misma funcionalidad que en Windows
Whois
Se usa para saber quién es el dueño del dominio, cuándo caduca dicho dominio, para ver los registros configurados, datos de contacto, etc.
SSH
Comando para ejecutar terminales en máquinas remotas de forma segura.


TCPdump
Sirve para inspeccionar el tráfico de las diferentes interfaces de una máquina y así poder obtener los paquetes intercambiados.
Ngrep
TCPdump pero con filtro para escoger que se revisa en los paquetes
NMAP
Sirve para determinar qué hosts están vivos en una red y para hacer escaneos de diversos modos.
Netcat
Sirve para enviar o recibir información de una conexión. Comando flexible pero requiere de conocimiento previo
Lsof
Sirve tanto para saber si un fichero en línea tiene algún servicio y cuantos tiene.
IPtraf
Exclusivo de Linux, Tiene una interfaz ncurses (texto) para analizar en tiempo real el tráfico que pasa por una interfaz. Permite trabajar a bajo nivel y ver qué pares de conexiones hay establecidas en cada máquina, viendo en detalle el tráfico por pareja de conexión, todo esto en tiempo real.
