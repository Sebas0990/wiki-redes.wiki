PROCEDIMIENTO
Campus: Lo primero fue hacer un subneteo para 4 vlans, cada una con 254 usuarios. La 55 quedo en el rango de 191.62.0.0 a 191.62.0.255, la 40 de 191.62.1.0 a 191.62.1.255, la 20 de 191.62.2.0 191.62.2.255 y la 35 de 191.62.3.0 a 191.62.3.255, y los 4 con la mascara 255.255.255.0. Ya con esta informacion, se le asigno a los 12 computadores su respectiva ip y mascara y se conectaron en el puerto correspondiente a su vlan asignada, para la 55 se usaron los puertos f0/21-24, para la 40 los f0/16-20, para la 20 la f0/11-15 y para la 35 f0/07.10.

![imagen_2022-11-03_111554743](https://user-images.githubusercontent.com/88167644/199775074-e6623383-2b0d-4ba1-a2a3-b59967f80943.png)

Luego se configuraron las vlan 55, 20, 40, 35 y 99 en sus puertos respectivos de los switches 1, 2 y 4, la 99 se uso para conectarse entre switches sin interponerse entre otras vlan.

![image](https://user-images.githubusercontent.com/88167644/199776182-f0584012-bca4-4a86-a08e-c3956fcace41.png)

Lo siguiente fue configurar el switch central, y truncar los puertos que tenían conexiones entre switches.

![image](https://user-images.githubusercontent.com/88167644/199777873-5d782d11-e62a-47b1-b6ed-003961e7fe0c.png)

y por ultimo, se configuro el router.
![image](https://user-images.githubusercontent.com/88167644/199778860-7331699c-b54d-4369-a344-e918c1595405.png)


Routers: 

Casa inteligente: Casa Inteligente: La configuración de la casa inteligente fue bastante automática, como debería ser en la vida real, donde tanto los dispositivos IoT como la cafetera y la “ventana”, y los dispositivos “normales” como el celular y el PC se conectaron al GateWay a través de DCHP, y el Gateway si se le asignó una IP manualmente, siendo esta 192.168.52.1 con la máscara 255.255.255.0, y se habilitó el módulo de conexión inalámbrica (Wireless) con SSID de HomeGateway. Depués en los dispositivos inalámbricos se aplicó este SSID a la configuración y la conexión fue exitosa.

![image](https://user-images.githubusercontent.com/88167644/199797600-94bc559f-40a8-4c42-bce6-796cfad9ea2a.png)

![image](https://user-images.githubusercontent.com/88167644/199797630-b947c723-7f09-4ee2-9fea-adbb065acb57.png)


Oficina:

Servidores: Para los servidores se hizo un subneteo para 30 usuarios en cada servidor, dando como resultado las IPs 13.110.4.1 y 13.110.4.33, cada servidor usa la mascara 255.255.255.224, adicionalmente se habilito el servicio de dns para entrar al html alojado en el servidor.

![image](https://user-images.githubusercontent.com/88167644/199790160-ac163af2-2afb-48f7-b896-ee7c004fe216.png)

![image](https://user-images.githubusercontent.com/88167644/199796820-441a7034-36cc-49e1-b014-1352ddc582f3.png)


Socket: Para el socket se hicieron 2 programas en python, uno para los pc de campus, y otro para el servidor web, el de los pc se encarga de conectarse a el servidor con el protocolo TCP, envía un mensaje con un numero, luego recibe de vuelta el mismo mensaje y le suma 1 al numero, para luego re enviarlo. Y el del servidor se encarga de crear un PDU para recibir y reenviar el mensaje que le llega del pc.

![image](https://user-images.githubusercontent.com/88167644/199791963-8e7045fa-43aa-4386-ad2f-8dd5942b00f3.png)


![image](https://user-images.githubusercontent.com/88167644/199791739-508f742b-a358-477c-b1c4-b6a01c02067c.png)


VERIFICACION:

Campus: En cuanto a lo que fue la sección de campus, esta presentó el mayor inconveniente para las pruebas debido a la volatilidad del programa, tomando en cuenta que con la configuración requerida por el proyecto en si y sin ningún cambio en estas mismas, donde una prueba simple de PING podría funcionar perfectamente o el envió de un paquete ya fuese entre la misma o distintas VLANs también resultaba “succesful”, o en otros momentos solo funcionaba entre la misma VLAN, o viceversa.

![image](https://user-images.githubusercontent.com/88167644/199789561-562db066-4849-4f71-b38b-78ab7fcd8349.png)

Oficinas: Este es un caso interesante en cuanto a la verificación que fue usada, más que todo debido al hecho de que en un principio todo funcionaba a la perfección, y las conexiones al LAP inalámbricas no tenían fallo alguno, igual con las conexiones cableadas, desafortunadamente, este ya no es el caso para el momento de escritura de esta wiki, donde las conexiones cableadas siguen funcionando sin problema, pero la conexión con el LAP es inestable y puede fallar sin previo aviso y su solución está siendo evitada por un error.

![image](https://user-images.githubusercontent.com/88167644/199793219-db8ab103-bc40-4aa2-a6ce-5e8bc2ad36d4.png)

![image](https://user-images.githubusercontent.com/88167644/199793253-dc15f5d1-eca5-4376-acd6-f916d194af28.png)

Casa Inteligente: Este fue de todos el que mostró un funcionamiento al 100% incluso cuando estaba basado 90% en inalámbrico, donde tanto los clientes inalámbricos como el PC cableado perfectamente mantuvieron conexión exitosa.
 
![image](https://user-images.githubusercontent.com/88167644/199796441-9ab77a55-1676-4f11-b675-2bccfedcba8d.png)

ANALISIS:

Como se pudo apreciar en la verificación de las conexiones, el problema suele ser la configuración del router, la cual suponemos que no hicimos debidamente ya que internamente en cada sección de la red (casa, campus, etc.) todo funciona con normalidad, pero a la hora de mover datos entre estas zonas, no se pudo realizar.

FUENTES UTILIZADAS:

Prieto Fernández, R. (no date) Enrutamiento Entre vlans con packet tracer, Raúl Prieto Fernández. Available at: https://www.raulprietofernandez.net/blog/packet-tracer/enrutamiento-entre-vlans-con-packet-tracer (Accessed: November 3, 2022). 

eclassvirtual (2019) Wireless LAN controller Y Lightweight Access Point, YouTube. YouTube. Available at: https://www.youtube.com/watch?v=RQeCZtRqhT0&amp;ab_channel=eclassvirtual (Accessed: November 3, 2022). 

Fernández Prieto, R. (no date) Configuración de Vlans en packet tracer, Raúl Prieto Fernández. Available at: https://www.raulprietofernandez.net/blog/packet-tracer/configuracion-de-vlans-en-packet-tracer (Accessed: November 3, 2022). 

kyateyatiende, kyateyatiende (2013) Packet tracer: Configuración de Vlans para una red de un campus Universitario, Instituto. parte 1, YouTube. YouTube. Available at: https://www.youtube.com/watch?v=gj3s04TCGmE&amp;ab_channel=kyateyatiende (Accessed: November 3, 2022). 

MasterHeHeGar, M.H.H.G. (2013) 19 - cómo configurar un access point para una red inalámbrica en packet tracer (CyERD), YouTube. YouTube. Available at: https://www.youtube.com/watch?v=2bir37EqT1A&amp;ab_channel=MasterHeHeGar (Accessed: November 3, 2022). 

cisco networking academia (no date) Networking Essentials 2.0. cisco. Available at: https://lms.netacad.com/course/view.php?id=1390998. 

AquiHayDeTodo (2018) Servicio HTTP EN Cisco packet tracer, YouTube. YouTube. Available at: https://www.youtube.com/watch?v=_qrrhmP_zOw (Accessed: November 3, 2022). 