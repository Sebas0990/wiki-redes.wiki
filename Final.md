PROCEDIMIENTO
Campus: Lo primero fue hacer un subneteo para las 4 vlans, la 55 quedo en el rango de 191.62.0.0 a 191.62.0.255, la 40 de 191.62.1.0 a 191.62.1.255, la 20 de 191.62.2.0 191.62.2.255 y la 35 de 191.62.3.0 a 191.62.3.255, y los 4 con la mascara 255.255.255.0. Ya con esta informacion, se le asigno a los 12 computadores su respectiva ip y mascara y se conectaron en el puerto correspondiente a su vlan asignada, para la 55 se usaron los puertos f0/21-24, para la 40 los f0/16-20, para la 20 la f0/11-15 y para la 35 f0/07.10.

![imagen_2022-11-03_111554743](https://user-images.githubusercontent.com/88167644/199775074-e6623383-2b0d-4ba1-a2a3-b59967f80943.png)

Luego se configuraron las vlan 55, 20, 40, 35 y 99 en sus puertos respectivos de los switches 1, 2 y 4, la 99 se uso para conectarse entre switches sin interponerse entre otras vlan.

![image](https://user-images.githubusercontent.com/88167644/199776182-f0584012-bca4-4a86-a08e-c3956fcace41.png)

Lo siguiente fue configurar el switch central, y truncar los puertos que tenían conexiones entre switches.

![image](https://user-images.githubusercontent.com/88167644/199777873-5d782d11-e62a-47b1-b6ed-003961e7fe0c.png)

y por ultimo, se configuro el router.
![image](https://user-images.githubusercontent.com/88167644/199778860-7331699c-b54d-4369-a344-e918c1595405.png)


Routers: 

Casa inteligente:

Oficina

Servidores:

Socket:

VERIFICACION:

RESULTADOS Y ANALISIS: