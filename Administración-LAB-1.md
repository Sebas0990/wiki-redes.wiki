## 1. Topologia de Red

![imagen_2023-02-18_173138890](https://user-images.githubusercontent.com/88167644/219902279-2144cf3e-2810-4d3f-849b-67f281d55b2a.png)

## 2. configuración de vlan

![image](https://user-images.githubusercontent.com/84819474/219908891-722b5e70-a4f1-4c49-8382-dcdd387538ac.png)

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

### Configurar la dirección de interfaz de administración
* interface vlan99
* ip address 172.20.8.10 255.255.255.0
* no shutdown


## 3. Configuracion de servidor DHCP
## 4. Configurar switches
## 5. Configurar multilayer switch
## 6. Configurar DMZ
## 7. Configurar internet
## 8. Hacer access list