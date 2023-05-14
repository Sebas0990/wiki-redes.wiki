## 1. Servicios de Red Requeridos:

**Configuración de DHCP:**
Este fue el protocolo que utilizamos para la asignación de iPv6 dinamicaspara todos los nodos. Para los casos de dispositivos como router o servidor de la red configuramos una pool de direcciones IP que se utilizarán para asignar a los dispositivos. En los dispositivos que se conecten a la red como usuarios, habilitamos la opción de obtener una dirección IP automáticamente a través de DHCP en la configuración de la interfaz del dispositivo.

**Configuración de DNS:**
Este es el Sistema de Nombres de Dominio (DNS) que utilizamos para darle un dominio a la dirección IP de nuestro servidor WEB. En este caso la IP http://2001:1200:C4:2::1 se convirtio en http://cisco.com. De esta manera sin importa cual de los dos utilicemos estaremos accediendo al mismo sitio.

**Configuración de VLAN:**
Las redes de área local virtuales (VLAN) nos permitieron segmentar las redes Intranet tanto de Bogota como de Madrid en múltiples redes lógicas. En el router o switch de la red se deben crear las VLAN y asignarles un número de identificación. Además, se deben asignar los puertos que se utilizarán para conectar los dispositivos a cada VLAN y crear los empaquetamientos de datos correspondientes para permitir la comunicación entre dispositivos de la misma o distinta Vlan sin importa el Switch al que estuvieran conectados. Posteriormente conectamos los PC al puerto de su Vlan correspondiente de manera que pudieran obtener su dirección IP correspondiente a su Vlan por medio del DHCP previamente configurado.


**Configuración de UDP:**
UDP (User Datagram Protocol) es un protocolo de comunicación en redes de computadoras que se utiliza para el intercambio de datos en Internet y otras redes. UDP es un protocolo de transporte sin conexión, lo que significa que no establece una conexión antes de transmitir datos. En lugar de ello, UDP simplemente envía los datos a través de la red y espera que lleguen a su destino.
Una de las principales ventajas de UDP es su velocidad, ya que no tiene la sobrecarga asociada con la creación y mantenimiento de conexiones. Sin embargo, esta ventaja también puede ser una desventaja, ya que UDP no garantiza la entrega de paquetes o el orden en que se reciben. Por lo tanto, UDP es adecuado para aplicaciones que no requieren una transferencia de datos confiable y en tiempo real, como la transmisión de audio y video en tiempo real, los juegos en línea y las consultas de DNS.

**Configuración de TCP:**
TCP (Transmission Control Protocol) es un protocolo de comunicación en redes de computadoras que se utiliza para el intercambio de datos en Internet y otras redes. A diferencia de UDP, TCP es un protocolo de transporte orientado a conexión, lo que significa que establece una conexión antes de transmitir datos.
Una vez que se ha establecido la conexión, TCP garantiza la entrega confiable y ordenada de los paquetes de datos enviados entre los dispositivos de origen y destino. Para asegurar la entrega confiable, TCP utiliza un mecanismo de control de flujo y un mecanismo de retransmisión de paquetes perdidos o corruptos.
TCP es más lento que UDP debido a la sobrecarga adicional de establecer una conexión y garantizar la entrega confiable de los datos, pero es más adecuado para aplicaciones que requieren una transferencia de datos confiable, como la transferencia de archivos, correo electrónico y navegación web.
En resumen, UDP es adecuado para aplicaciones que requieren una transferencia de datos en tiempo real y no confiable, mientras que TCP es adecuado para aplicaciones que requieren una transferencia de datos confiable pero no necesariamente en tiempo real.

## 2. Acceso al Servidor WEB:

Debido a que nuestro servidor WEB sale de un Servidor Remoto es necesario que el navegador realice una solicitud al puerto 80 para solicitudes HTTP o al 443 para conexiones HTTPS y el servidor responde con los datos solicitados. En este caso los computadores que tienen permitido el acceso en la ACL a este servidor web con la PC2 de la Intranet Bogota y la PC5 de la Intranet Madrid, como podemos observar en el ejemplo:

![image](https://github.com/Sebas0990/wiki-redes/assets/84819474/7a8c269a-42ba-4863-bb97-74e790e5769b)
![image](https://github.com/Sebas0990/wiki-redes/assets/84819474/d761d36d-af22-4cbf-9d09-2051ff83ae55)
![image](https://github.com/Sebas0990/wiki-redes/assets/84819474/74e02eab-4c1a-43cd-852c-c980c56f0b5a)
![image](https://github.com/Sebas0990/wiki-redes/assets/84819474/601ca6e5-e86f-40af-86a8-e44de98cbd32)
![image](https://github.com/Sebas0990/wiki-redes/assets/84819474/9128d597-7967-4eab-8622-cfc2ecafbb81)

## 3. Configuración SNMP:

El SNMP (Simple Network Management Protocol) es un protocolo de red que permite a los administradores de la red acceder a la información de los dispositivos en la misma como lo son, satos sobre su estado, configuración, rendimiento y uso de recursos. Adicionalmente nos permite la configuración de manera remota.

Por otro lado este tiene un flujo bidireccional mediante el uso de "get" y "set". El administrador envía un mensaje "get", este mensaje contiene la información que se espera recibir dede una base de datos que contiene la información de los dispositivos de la red conocida como MIB para Base de Información de Gestión. Para esta solicitud en SNMP contesta con un "get-response" que contiene la información solicitada en la variable MIB.

En caso de que el administrador desee cambiar la información en una variable MIB en el dispositivo de red, utilizaria un mensaje "set" con la nueva información que se desea cambiar en la variable MIB. El SNMP contesta con un "set-response" para confirmar que el cambio se a realizado de manera exitosa.

Para aplicar esto en Cisco Packet Tracer configuramos SNMP en la Vlan 100 de la red Bogotá (Departamento de Tecnología) y la Vlan 100 de la red Madrid (Vicepresidencia) para esto seguimos los siguientes pasos:

1. Seleccionamos el Router o los Switches de la red y entramos al CLI.
> Router# configure terminal

> Router(config)#
2. Le damos nivel de acceso lectura/escritura para que puedan gestionar sus respectivas Intranets.
> Router(config)# snmp-server community Red-rw RO

> Router(config)# snmp-server community Red-ro RW
3. Configuramos el acceso con la dirección ip 2001:1200:A4:2: : en la Intranet Bogota y 2001:1200:B4:2: : desde la Intranet Madrid para permitir el acceso desde las Vlan 100
> snmp-server host [Dirección IP] Red-rw

snmp-server host [Dirección IP] Red-ro
4. Por ultimo, guardamos la configuración.
> write memory 

Por otro lado necesitamos denegar el uso de SNMP a las demás VLANs por medio de un ACL:

1. Al igual que para configurara en SNMP nos dirigimos al CLI.
2. Creamos la lista de acceso que permita el trafico SNMP desde la vlan 100:
> ipv6 access-list Ges

> permit udp (2001:1200:A4: 100::/64 o 2001:1200:B4: 100::/64) any eq snmp

> deny ipv6 any any

3. Si queremos denegar el trafico desde una vlan en especifico como para este ejemplo la Vlan 50 de la Intranet Bogota, usaremos el codigo:
> ipv6 access-list Ges

> deny udp 2001:1200:A4:50::/64 any eq snmp

> deny ipv6 any any
4. Por ultimo, aplicamos la ACL a las interfaces correpondientes:


2. En el segmento de "Seguridad y Calidad de Servicio" damos click a "Configuración".
3. Seleccionamos "Lista de Control de Acceso" y en "Agregar" creamos una nueva lista de control de acceso.
4. Le damos uno nombre y en acción predeterminada seleccionamos "Denegar".
5. Configuramos una regla de manera que le permita el trafico SNMP únicamente a las vlan 100 de cada una de las corespondientes intranets y por el contrario lo deniegue para las demas VLANs.

![image](https://github.com/Sebas0990/wiki-redes/assets/84819474/c30e4d7c-5a59-4f1e-98cd-a51319974e78)
![image](https://github.com/Sebas0990/wiki-redes/assets/84819474/8d799335-476e-432a-8992-5853092e32e5)
![image](https://github.com/Sebas0990/wiki-redes/assets/84819474/ad1c2136-2707-4906-b54e-23b9c85b6937)
![image](https://github.com/Sebas0990/wiki-redes/assets/84819474/24d91696-1947-49c0-a1a0-6c4042f721c8)

## 4. Analizis de Errores:
En cuanto a los errores que encontramos durante el desarrollo, principalmente, lo que más nos afectó fue el hecho de que al estar basado en el laboratorio 2, el cual no lo realizamos de la mejor manera, tuvimos que solucionar cualquier error que hubiese quedado de ese laboratorio. Los errores que encontramos son:

**No se logró configurar el puente:**
Este error se solucionó aplicando una configuración correcta del CLI, pues en el lab 2 se nos olvidó algo tan simple como la parte de tunnel destination (y la dirección IPv4), lo que, por obvios motivos, no permitió un correcto funcionamiento.

**Configuración de comunicación entre VLANs:**
Este error se solucionó con la configuración correcta específicamente de los routers, pues como no se estaban dando interfaces virtuales correctas para las diferentes VLANs, la comunicación entre las mismas estaba siendo denegada por el router.

Aparte de estos errores encontrados, vimos que tanto el servidor DNS como el DHCP presentaron fallas y estuvimos a punto de simplemente borrar el servidor DHCP y permitir que el router usara su función para simular un servidor, pero eventualmente se logró al configurar los switches con “ip dhcp pool (y nuestras IPs)”, después de esto el servidor envió de forma correcta las IPs y los PCs no tuvieron problema al recibirlas, y, al a ver configurado correctamente el DHCP, el DNS funcionó a la perfección.

## 5. Conclusión:
SNMP nos pareció bastante útil, principalmente por la capacidad de modificación de parámetros entre diferentes dispositivos, aunque claramente esto no viene de mucha utilidad en una simulación como lo es packet tracer, pues se pueden hacer modificaciones de todos los dispositivos en la red sin restricción alguna como un tipo de administrador omnipotente; en la vida real, tomando en cuenta que cada administrador tiene un área de experticia y un área en la que puede operar, la capacidad de hacer modificaciones de configuración sin tener que ir físicamente al lugar donde se encuentra el dispositivo es una ventaja monumental. 

Por otra parte, esto también acelera ciertos procesos dentro de una compañía (en donde vemos el mejor uso para esta herramienta), como lo es el acenso y modificación de permisos de un empleado o, de forma análoga, el despido o revocación de dichos permisos. Generalmente, vemos SNMP como una herramienta de calidad de vida, pues acelera ciertos procesos e innova de tal forma que algunas acciones que tomarían más tiempo y esfuerzo de otra forma se vuelven fáciles de hacer, replicar y accionar, junto con hacer esa lentitud mencionada antes, esencialmente, redundante e innecesaria.