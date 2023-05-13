## 1. Soporte de gestión de red en ambas Intranet utilizando el estándar SNMP.

Para esto configuramos SNMP en la Vlan 100 de la red Bogotá (Departamento de Tecnología) y la Vlan 100 de la red Madrid (Vicepresidencia) para esto seguimos los siguientes pasos:

1. Seleccionamos el Router o los Switches de la red y entramos al CLI.
> Router# configure terminal

> Router(config)#
2. Le damos nivel de acceso lectura/escritura para que puedan gestionar sus respectivas Intranets.
> Router(config)# snmp-server community Red-rw RO

> Router(config)# snmp-server community Red-ro RW
3. Configuramos el acceso con la dirección ip 2001:1200:A4:2:: en la Intranet Bogota y 2001:1200:B4:2:: desde la Intranet Madrid para permitir el acceso desde las Vlan 100
> snmp-server host [Dirección IP] Red-rw

snmp-server host [Dirección IP] Red-ro
4. Por ultimo, guardamos la configuración.
> write memory 

Por otro lado necesitamos denegar el uso de SNMP a las demás VLANs por medio de un ACL:

1. Al igual que para configurara en SNMP nos dirigimos al CLI.
2. En el segmento de "Seguridad y Calidad de Servicio" damos click a "Configuración".
3. Seleccionamos "Lista de Control de Acceso" y en "Agregar" creamos una nueva lista de control de acceso.
4. Le damos uno nombre y en acción predeterminada seleccionamos "Denegar".
5. Configuramos una regla de manera que le permita el trafico SNMP únicamente a las vlan 100 de cada una de las corespondientes intranets y por el contrario lo deniegue para las demas VLANs.