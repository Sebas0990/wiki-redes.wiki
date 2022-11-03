PROCEDIMIENTO
Campus: Lo primero fue hacer un subneteo para 4 vlans, cada una con 254 usuarios. La 55 quedo en el rango de 191.62.0.0 a 191.62.0.255, la 40 de 191.62.1.0 a 191.62.1.255, la 20 de 191.62.2.0 191.62.2.255 y la 35 de 191.62.3.0 a 191.62.3.255, y los 4 con la mascara 255.255.255.0. Ya con esta informacion, se le asigno a los 12 computadores su respectiva ip y mascara y se conectaron en el puerto correspondiente a su vlan asignada, para la 55 se usaron los puertos f0/21-24, para la 40 los f0/16-20, para la 20 la f0/11-15 y para la 35 f0/07.10.

![imagen_2022-11-03_111554743](https://user-images.githubusercontent.com/88167644/199775074-e6623383-2b0d-4ba1-a2a3-b59967f80943.png)

Luego se configuraron las vlan 55, 20, 40, 35 y 99 en sus puertos respectivos de los switches 1, 2 y 4, la 99 se uso para conectarse entre switches sin interponerse entre otras vlan.

![image](https://user-images.githubusercontent.com/88167644/199776182-f0584012-bca4-4a86-a08e-c3956fcace41.png)

Lo siguiente fue configurar el switch central, y truncar los puertos que tenían conexiones entre switches.

![image](https://user-images.githubusercontent.com/88167644/199777873-5d782d11-e62a-47b1-b6ed-003961e7fe0c.png)

y por ultimo, se configuro el router.
![image](https://user-images.githubusercontent.com/88167644/199778860-7331699c-b54d-4369-a344-e918c1595405.png)


Routers: Una vez se conectan los Router entre ellos pasamos al Subneteo para asignarle ip a cada uno dentro de la red wan.

![image](https://user-images.githubusercontent.com/88167644/199801843-5ba67ed3-e1d6-497e-bf96-eefad68a4963.png)

![image](https://user-images.githubusercontent.com/88167644/199801971-c03b37d0-e5a7-4089-953f-5fbdc89748bc.png)

Se aplica la respectiva ip al serial del router junto con la mascara de subred para que todos estén dentro de la misma red. Y se realiza un show ip route para saber si los routers si se están comunicando entre ellos.

![image](https://user-images.githubusercontent.com/88167644/199802646-8ae6b1c1-1aa7-4ba9-88a4-5de1c2c54b80.png)


Casa inteligente: Casa Inteligente: La configuración de la casa inteligente fue bastante automática, como debería ser en la vida real, donde tanto los dispositivos IoT como la cafetera y la “ventana”, y los dispositivos “normales” como el celular y el PC se conectaron al GateWay a través de DCHP, y el Gateway si se le asignó una IP manualmente, siendo esta 192.168.52.1 con la máscara 255.255.255.0, y se habilitó el módulo de conexión inalámbrica (Wireless) con SSID de HomeGateway. Después en los dispositivos inalámbricos se aplicó este SSID a la configuración y la conexión fue exitosa.

![image](https://user-images.githubusercontent.com/88167644/199797600-94bc559f-40a8-4c42-bce6-796cfad9ea2a.png)

![image](https://user-images.githubusercontent.com/88167644/199797630-b947c723-7f09-4ee2-9fea-adbb065acb57.png)

La configuración no se hace desde el LAP por la falta de capacidad de configuración, si no desde el WLC, el cual debe ser conectado al servidor desde los servicios de DCHP y poner tanto la IP del WLC como su máscara de subred y la default Gateway.

![image](https://user-images.githubusercontent.com/88167644/199801470-5c318c0c-5092-4450-8156-1512423b16f5.png)

Oficina: La configuración de este segmento fue la segunda más interesante después de campus, debido a la hibridación entre cableado e inalámbrico. La configuración de IPs no es nada nuevo comparado con el resto de segmentos, y la parte de cableado funciona sin ningún problema después de su conexión.

![image](https://user-images.githubusercontent.com/88167644/199801256-71a6638a-1d34-4157-8840-62393bd25ee8.png)

La parte inalámbrica fue la que mostro la mayor complicación en cuanto a su configuración debido al uso de un LAP (Lightweight Access Point) y un WLC (Wireless LAN Controller) sin configurar, estos con sus IPs correspondientes.

![image](https://user-images.githubusercontent.com/88167644/199801340-d9b63e48-9ba7-47ce-9949-18229eeb5355.png)

![image](https://user-images.githubusercontent.com/88167644/199801381-8b944864-8e55-4513-8725-d6aea4d68b11.png)


Ya se puede ignorar el lado del servidor, ahora, desde el PC lo que toca hacer es entrar a la IP del WLC desde el buscador web, donde se configura tanto la IP del LAP, como su máscara y la SSID y contraseña que tendrá la red (la imagen a continuación no es de nuestra procedencia debido a un error de reconexión de servidores que parece ser causado por inestabilidad de Packet Tracer).

![image](https://user-images.githubusercontent.com/88167644/199801564-f7cfc4dd-a3ad-47d6-8521-e3c5571913b2.png)

![image](https://user-images.githubusercontent.com/88167644/199801609-9e0df26c-a649-4a8e-ade5-5346a3c453ac.png)

![image](https://user-images.githubusercontent.com/88167644/199801651-0733022a-9543-4351-a1d7-6b8f087a2ae3.png)

![image](https://user-images.githubusercontent.com/88167644/199801692-305f41ef-73d3-4c89-b701-ba2cb5eba321.png)

![image](https://user-images.githubusercontent.com/88167644/199801726-d69cbac2-f17a-48b6-97c9-e132351adce7.png)

Ya después de esto, se puede poner la IP del WLC en el LAP para que funcione como el conector para los dispositivos inalámbricos, después, en los dispositivos en la configuración o en PC Wireless se busca la SSID (ADMIN) y la contraseña (WPA2: Admin123), lo cual los conecta al LAP, y permite también conexión entre la parte cableada e inalámbrica.

![image](https://user-images.githubusercontent.com/88167644/199802432-50149d13-9bbd-4693-a890-fa3d60d8b2e8.png)

![image](https://user-images.githubusercontent.com/88167644/199802457-c8acb159-db2b-4e9f-883a-d9f08e7083c6.png)

![image](https://user-images.githubusercontent.com/88167644/199802539-a0cb6987-e2b5-47d0-8e8e-ed9517270e2f.png)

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