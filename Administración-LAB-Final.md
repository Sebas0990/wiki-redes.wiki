## 1. Soporte de gestión de red en ambas Intranet utilizando el estándar SNMP.

Para esto configuramos SNMP en la Vlan 100 de la red Bogotá (Departamento de Tecnología) y la Vlan 100 de la red Madrid (Vicepresidencia) para esto seguimos los siguientes pasos:

1. Seleccionamos el Router o los Switches de la red y entramos a su pestaña de configuraciones.
2. En la pestaña de servicios elegimos el de SNMP y agregamos una nueva comunidad con el boton de "Agregar"
3. Le ponemos nombre a la comunidad y le damos nivel de acceso lectura/escritura para que desde las vlan 100 se puedan gestionar sus respectivas Intranets.
4. Configuramos la contraseña o "Cadena de Comunidad" que es la cable que utilizaremos para autenticar las solicitudes de este servicio de manera segura, evitando accesos no autorizados.
5. Configuramos los puertos 161 y 162 para las solicitudes entrates y salientes respectivamente

Por otro lado necesitamos denegar el uso de SNMP a las demás VLANs por medio de un ACL:

1. Al igual que para configurara en SNMP nos dirigimos a la pestaña de "Configuración".
2. En el segmento de "Seguridad y Calidad de Servicio" damos click a "Configuración".
3. Seleccionamos "Lista de Control de Acceso" y en "Agregar" creamos una nueva lista de control de acceso.
4. Le damos uno nombre y en acción predeterminada seleccionamos "Denegar".
5. Configuramos una regla de manera que le permita el trafico SNMP únicamente a las vlan 100 de cada una de las corespondientes intranets y por el contrario lo deniegue para las demas VLANs.