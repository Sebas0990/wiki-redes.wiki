### Esquema Direccionamiento


![image](https://user-images.githubusercontent.com/84819474/229936128-398d8bc5-20ef-47bd-a7aa-c3f6bcfbdcac.png)


### Topología de Red


![image](https://user-images.githubusercontent.com/98623952/229635488-4e31e3fe-0fed-484c-9a21-1f59bb5adde7.png)


### Configurar Servicios de Red

**RED BOGOTÁ:**

1. Lo primero que hicimos fue configurar las Vlan, con su debido encapsulamiento y dirección iPv6

![image](https://user-images.githubusercontent.com/84819474/229949280-7c52def7-dc05-4ffa-a8f6-3853d4b08ee1.png)

2. Posteriormente nos enfocamos en la capa física y truncamos los puertos interconectados entre los switches y con el router. Con esto ya podemos definir cuales son los puertos correspondientes a cada vlan.

![image](https://user-images.githubusercontent.com/84819474/229950306-dfaf1a08-03ed-4c56-8342-339f0794ad3e.png)

3. Verificamos el estado de las Vlan con sus respectivas direcciones en los switches. 

![image](https://user-images.githubusercontent.com/84819474/229950345-fd1a10ab-8dec-47b3-b979-1fc40d5a2368.png)

4. Realizamos las configuraciones correspondientes a la Vlan nativa. Activamos la vlan para cada uno de los switches y le otorgamos su dirección Ipv6 correpondiente. 

![image](https://user-images.githubusercontent.com/84819474/229950379-8251eaab-365f-4d7b-88f1-0c3a9589b737.png)

5. Activamos la opción de iPv6 automatico para definir la dirección de red en cada uno de los 4 computadores y verificamos que la dirección fuera coherente con la Vlan correpondiente. 

![image](https://user-images.githubusercontent.com/84819474/229950435-571249f0-fc8b-4eb4-8f04-475712d65005.png)

6. Por último comprobamos que la configuración se haya realizado de manera correcta haciendo ping entre computadores de la misma Vlan, distinta Vlan y entre PC y Router. 

![image](https://user-images.githubusercontent.com/84819474/229950529-31832397-3a89-4ccf-b184-eea31f901b23.png)

7. Se realizo el proceso de routing. Primero se les otorgo una dirección Ipv6 a los routers para habilitar la comunicación serial y posteriormente se hizo el routing para tener la tabla de enrutamiento. 

![image](https://user-images.githubusercontent.com/84819474/229950562-5d3c2fbc-f08c-4baf-829c-9c24b3fc60cd.png)

8. Por último se hizo la comprobación de la entrega de paquetes para cada uno a de las conexiones, para comprobar la entrega. 

> **En la misma Vlan:**

> ![image](https://user-images.githubusercontent.com/84819474/229951593-80674db9-52d9-4612-af60-1ac72c27d54f.png)

> **En distinta Vlan:**

> ![image](https://user-images.githubusercontent.com/84819474/229952017-b8d8fa01-dfb4-486c-bf58-20743a0d4ccc.png)


**RED MADRID:**

1. Al igual que en la primera red, configuramos las Vlan con su respectivo encapsulamiento y configuramos cada puerto de acuerdo a esto. Los puertos entre switches estan truncados y los que van a los PC estan habilitados para su correspondiente subred.

![image](https://user-images.githubusercontent.com/84819474/229953516-48a626fb-da79-4a23-98a2-90347436975d.png)

2. Por otro lado, configuramos las ip de cada uno de los PC ed manera estatica.

![image](https://user-images.githubusercontent.com/84819474/229954254-c0b46b96-9011-4b6d-ac61-535054eaec15.png)

3.  Por ultimo configuramos default gateaway para cada una de las vlan y activaremos el comando dual-ipv4-and-ipv6 default

![image](https://user-images.githubusercontent.com/84819474/229954876-1016d106-2889-4f65-a9f7-070121a82e77.png)
![image](https://user-images.githubusercontent.com/84819474/229954976-bbc45065-153c-44d3-9704-e0809262617f.png)

4. Por ultimo comprobamos la conectividad por medio del comando ping.

![image](https://user-images.githubusercontent.com/84819474/229955403-543fb662-016e-4ccd-aa03-da246ed30dfc.png)

### Access List

La acces list debe de estar en el router ISP_NET y el ISP_FL, estos se encargan de que el rango de red de Madrid y el de Bogotá vayan por el camino correcto dado por las pautas del departamento de tecnología.

![image](https://user-images.githubusercontent.com/84819474/229954657-db7b3d57-7724-4181-8d74-fbb6823caedb.png)


### Servicio de Migración

Para el uso de servicios de migración decidimos integrar un Tunneling que comunicara las redes de Bogotá y Madrid que contaban con una dirección iPv6 a traves de la red de Internet que contaba con iPv4. esto lo logramos por medio del uso de Protocolos OSPF-EIGRP:

![image](https://user-images.githubusercontent.com/84819474/230232322-ca4c2e87-20a8-4f14-b191-715d62dcf3e1.png)
![image](https://user-images.githubusercontent.com/84819474/230232347-a950b211-da42-4887-8246-4eede43e40a6.png)
![image](https://user-images.githubusercontent.com/84819474/230232384-43db4e6c-e910-4e75-a5a2-2ed9f5f9b500.png)

### Pruebas de Conectividad:

Por ultimo hicimos las pruebas de conectividad correspondientes al laboratorio con el comando ping, para obtener los siguientes resultados:

![image](https://user-images.githubusercontent.com/84819474/230231932-c4e3468e-9c74-4e6f-bac5-8b998b3edc1a.png)
![image](https://user-images.githubusercontent.com/84819474/229955403-543fb662-016e-4ccd-aa03-da246ed30dfc.png)
![image](https://user-images.githubusercontent.com/84819474/229951593-80674db9-52d9-4612-af60-1ac72c27d54f.png)
![image](https://user-images.githubusercontent.com/84819474/229952017-b8d8fa01-dfb4-486c-bf58-20743a0d4ccc.png)



