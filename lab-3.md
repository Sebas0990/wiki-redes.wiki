miembros:  -Sebastian David Rodriguez Cortes -David Galeano Méndez -Camilo Andrés Navarro Ortiz

1. se conecto cada pc a su puerto correspondiente en el switch asignado, para que de esta forma concuerde con la topología propuesta.

2. luego se paso la cantidad de clientes, que es 254, a binario, para así ver cuantos 0s se tienen que reemplazar por unos y así darles espacio a los clientes, 254 en binario es 11111110, por lo que se remplazaron 8 0s de la mascara de subred por 1s, quedando la nueva mascara como 255.255.255.0 y una vez sabiendo esto, asignamos las 8 ip que usaríamos como limites de las 4 vlan

![unknown (1)](https://user-images.githubusercontent.com/88167644/195218239-bc6a2370-c017-4801-be7a-5bcdc38c70cc.png)

y luego asignamos las ip a cada pc, correspondiente a su vlan

<img width="121" alt="unknown - copia" src="https://user-images.githubusercontent.com/88167644/195218751-2050fbf1-1c62-470e-95c2-043adfca0b75.png">

3. 
![image](https://user-images.githubusercontent.com/88167644/195230465-49e0f43d-d7cd-4b0d-85df-1478aabc5c7a.png)

4. Para configurar los switches 1, 2, 4 se configuran las 4 vlan en los puertos asignados en el documento:
![unknown (4)](https://user-images.githubusercontent.com/88167644/195225995-c1e4075b-7a6e-4514-a99d-0eea8a17db2b.png)

Para el switch 3 se configuro su conexion con los otros 3 switch
![unknown (6)](https://user-images.githubusercontent.com/88167644/195227587-2812a5c0-5e08-49af-9092-9e1636b34da0.png)

y para el router, se configuro su conexion con el switch 3

![unknown (7)](https://user-images.githubusercontent.com/88167644/195229130-b296ae57-7c41-49b3-a315-a66b508e6f67.png)

5. se confirma con el comando show run en el router

6. se crearon durante la configuracion de los switches

7. se confirma con el comando show vlan

![imagen_2022-10-11_204229637](https://user-images.githubusercontent.com/88167644/195229449-2379914e-5908-41a6-9ea3-2af23f96f198.png)

8. se creo 4 subinterfaces en el paso 4, uno por cada vlan y tambien se configuro el protocolo de encapsulamiento

9. se confirma mandando un mensaje entre 2 pc de la misma vlan

10.se confirma usando Router# show sessions

11. se vuelve a mandar un mensaje entre 2 pc, primero 2 en la misma vlan, y luego entre 2 de distintas vlan, todo esto mientras se ejecuta el comando  show ip traffic en el router que este conectado a uno de estos pc.

Conclusión: confirmamos que todo lo aprendido en clase de las vlan y el subneteo funciona, y durante el desarrollo por error pusimos como ip de una vlan la que nos dieron al inicio, lo cual causo muchos errores pero pudimos corregirlo y ya se nos quedo que no se debe hacer eso.