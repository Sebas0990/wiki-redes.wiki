## 1. Topologia de Red

![imagen_2023-02-18_173138890](https://user-images.githubusercontent.com/88167644/219902279-2144cf3e-2810-4d3f-849b-67f281d55b2a.png)

## 2. configuración de vlan

![image](https://user-images.githubusercontent.com/84819474/219909194-7736b458-4fcb-4279-8b1f-611c9538a817.png)

![image](https://user-images.githubusercontent.com/84819474/219909740-54ed94b1-56b8-424a-a50c-c555855fa1e4.png)

![image](https://user-images.githubusercontent.com/84819474/219908891-722b5e70-a4f1-4c49-8382-dcdd387538ac.png)

En el caso de la red Bogotá se hizo uso de PVST para montar la topología

* vlan 50
* name Ing
* vlan 100
* name Tech
* vlan 99
* name Native

### Asignar puertos del switch a las VLANs
* interface range fa0/7-10
* switchport access vlan 50
* interface range fa0/11-15
* switchport access vlan 100
* end

### Configurar la Dirección de Interfaz de Administración
* interface vlan99
* ip address 172.20.8.10 255.255.255.0
* no shutdown


## 3. Configuracion de Servidor DHCP

Para este caso encapsulamos todo lo referente a las Vlans por medio de dot1q para que de esta manera cada una de las vlan pudiera obtener su direccion DCHP segun la vlan a la que pertenece, con el codigo ip helper-address 172.20.8.2
![image](https://user-images.githubusercontent.com/84819474/219909272-09cb789b-06bf-4985-ba76-f7b966de732f.png)
![image](https://user-images.githubusercontent.com/84819474/219909304-bad32526-cf33-453b-8c37-0ad27f5b8b09.png)

## 4. Configurar Switches y el Multilayer Switch

Para configurar los switches simplemente se hizo la configuración de las vlan y el trunkamiento entre ellos como en anteriores laboratorios:

![image](https://user-images.githubusercontent.com/84819474/219909574-4762f0a8-6a13-446e-a486-1b50e8949a53.png)

![image](https://user-images.githubusercontent.com/88167644/219909423-f449f3a3-2505-434e-adc6-228f07c7ad23.png)

## 5. Configurar DMZ

Para la parte del DMZ, la parte principal del procedimiento realizado en ese segmento fue la configuracion del servidor, tanto DNS, como web, en cuanto al servidor DNS, solo tocaba asignarle una IP al puerto mismo del servidor, y en cuanto al servicio DNS en si, se puso el nombre a la página web y se le escribio la IP de destino, la cual es la que se configura desde el mismo servidor WEB, aparte de esto, no se hace mucho más en ese segmento de red.

![image](https://user-images.githubusercontent.com/88167644/219909984-9051e67d-c8ae-4dba-a13f-fe341e75296d.png)
![image](https://user-images.githubusercontent.com/88167644/219909961-4cbc5531-8f3c-40dd-8764-4618fd17745a.png)
![image](https://user-images.githubusercontent.com/88167644/219909963-75fed6e3-55be-4860-a90b-8252338fa2f9.png)

## 6. Configurar Internet

En la parte de la internet, se conecto los routers através de los cables seriales DTE, instalandole al router en si el modulo WIC-1T, HWIC-2T o NM-4E para el uso de este cable dependiendo de la necesidad, el 1T para solo un puerto, el modulo 2T para dos puertos seriales y el 4E para 4 de estos puertos seriales (la convencion no es 4T debido a que la conexion, modelo y escala de estos modulos es diferente), despúes de eso se escribieron las IP en los puertos seriales requeridos para el funcionamiento.

![image](https://user-images.githubusercontent.com/88167644/219909988-0435277f-0ed8-4203-bc77-4cbd906a5bf5.png)

## 7. Hacer Access List

los access list se deben de crear en los routers de la zona de internet de la siguiente manera: 
![image](https://user-images.githubusercontent.com/88167644/219909834-bdc72388-79b6-4124-9fad-1bbc7504ba3c.png)
deben estar ubicados en el ISP_FL y el ISP_NET para poder desviar ciertos mensajes por ciertas rutas. 

## Bibliografía:
> https://www.youtube.com/watch?v=HmtxH5UlIS8&t=73s
> https://www.youtube.com/watch?v=MX7l_oJlfls&t=4s
> https://www.youtube.com/watch?v=0PoZA0r-r5c&t=368s
> https://www.youtube.com/watch?v=FvNVaEJc1xo&t=7s
> https://www.youtube.com/watch?v=5fPkwVBAc4A&t=332s
> https://www.youtube.com/watch?v=s-pyPyh3L4Y&t=27s
> https://www.youtube.com/watch?v=PbkRkG0RAcw&t=517s
> https://www.youtube.com/watch?v=WucmiYGduv4&t=160s
> https://www.youtube.com/watch?v=EhB2hM6j1oQ&t=507s&ab_channel=DynamicCoder
> https://www.youtube.com/watch?v=3XMyrIY2d2w&t=318s&ab_channel=marambiosisimo
> https://www.youtube.com/watch?v=VOX3gNV0Q58&t=478s&ab_channel=JorgeArmijo
> https://www.cisco.com/c/en/us/support/docs/ip/access-lists/26448-ACLsamples.html
> https://www.manageengine.com/network-configuration-manager/configlets/configure-dhcp-server-cisco.html
> https://eltallerdelbit.com/servidor-dhcp-packet-tracer/
> https://www.instructables.com/How-to-Give-a-Static-IP-to-Devices-in-CISCO-PACKET/

