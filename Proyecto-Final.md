## 1. Redes definidas por Software (SDN):

SDN, también conocido como “Software-defined Networking” por sus siglas en inglés, es una arquitectura de redes en la cual los dispositivos de redes están segmentados en su funcionalidad al separar tanto el plano de datos como del plano de control, de tal forma que solo ciertos dispositivos se encuentran encargados de cada uno de estos segmentos. En este escrito, se va a presentar una descripción de SDN, su funcionamiento, su importancia, entre otras cosas como demostración de porque fue este protocolo el usado en el proyecto final.

El plano de control es manejado por un controlador de red, en este caso usualmente se hablaría de los enrutadores, pero al ser manejado por software, se habla de un programa como tal, el cual se encarga de instruir al plano de datos el cómo se debe hacer él envió de estos, usualmente por un protocolo de control como lo es OpenFlow, y es el responsable de la toma de decisiones tanto de enrutamiento, como de políticas de red.

El plano de datos, por otra parte, son directamente los dispositivos físicos que son responsables del traspaso de datos, en este caso sí se puede hablar cómodamente de algo como un enrutador o un Switch. En el contexto de SDN, se les conoce como elementos de reenvío, los cuales actúan como nodos intermedios para la transmisión de paquetes de un lado a otro y se deben regir por las por las políticas de enrutamiento presentadas por el plano de control (controladores de red).

El SDN es importante debido a una serie de características que la han posicionado como una gran competidora en la gestión de redes. Para iniciar tenemos sus altos niveles de flexibilidad y agilidad que se logran a través de la separación del plano de control (Encargado de tráfico y comportamiento de la red) del plano de datos (Encargado del procesamiento y transferencia de datos) esto nos genera una gestión centralizada y programable de la red. A su vez, esto nos facilita general cambios y modificaciones rápidos a la red.

Gracias a este sistema de programación de manera centralizada, podemos manejar y gestionar los recursos de red de manera más eficiente a través del uso de SDN lo que por un lado nos permite gestionar de manera sencilla una red grande y compleja con gran facilidad de integración con nuevos servicios y aplicaciones y por otro generar una mejor optimización del tráfico y una reducción en los costos operativos lo que lo vuelve un método eficiente y de gran escalabilidad.

Adicionalmente, no podemos dejar de lado la gran innovación y desarrollo que promueve SDN debido a que como es una plataforma abierta y programable que fomenta la innovación y el desarrollo de nuevas aplicaciones y servicios. Los desarrolladores pueden crear y desplegar rápidamente nuevas funcionalidades en la red, lo que impulsa la experimentación y la evolución tecnológica.

En SDN, usualmente se implementa el plano de control como un controlador (driver) basado en software que, como fue mencionado anteriormente, utiliza un protocolo estandarizado (OpenFlow) para comunicarse con los dispositivos de red. Este controlador será el cerebro de cualquier operación realizada en esta red, y será el que permita a los administradores manejar la red en general.

Para iniciar, cuando un paquete cualquiera entra a la red, se encuentra con un dispositivo de plano de datos con SDN y el controlador se asegura de recibir cualquier información que el dispositivo de datos provea. Con la información recibida, el controlador coteja esta misma con políticas tanto de la red, de calidad de servicio, condiciones del tráfico actual y de seguridad.

Basado en el cotejamiento realizado, el controlador dará las indicaciones de como el paquete debe ser procesado, modificado o enviado a la red, es por esto mismo que el controlador se mantiene monitoreando constantemente la red y actualizando información de las políticas anteriormente mencionadas, modificando y actualizando sus instrucciones basándose en el análisis de la información presentada.

Hay una gran variedad de SDN que se clasifican a partir de su arquitectura y el enfoque utilizado. Sin embargo, estos no son excluyentes y pueden combinarse según las necesidades de la red. Los tipos de SDN son:

•	Basado en controlador: Esta es la versión más tradicional, donde un controlador centralizado tiene el control sobre la red y toma decisiones de enrutamiento y gestión. El controlador se comunica con los dispositivos de red a través de protocolos como OpenFlow para programar y controlar el comportamiento de la red.

•	Basado en enfoque de red virtual: En este caso se crean redes virtuales (VNs) dentro de una infraestructura física compartida. Cada VN tiene su propio plano de control y políticas de gestión independientes, lo que permite una mayor flexibilidad y aislamiento en la gestión de diferentes servicios o usuarios.

•	Basado en enfoque descentralizado: En este enfoque, la inteligencia y el control se distribuyen en varios puntos de la red, en lugar de estar centralizados en un controlador. Esto permite una mayor autonomía y resiliencia en la gestión de la red, ya que cada dispositivo de red puede tomar decisiones locales.

•	SDN en la nube: Este tipo de SDN se centra en la gestión y control de redes en entornos de nube. Permite una gestión centralizada y programable de la red en infraestructuras de nube, lo que facilita la implementación y configuración de servicios de red en entornos virtualizados.

Desde el lado de lado de las ventajas, principalmente se puede ver la flexibilidad mejorada de la red, pues se puede configurar y modificar dinámicamente desde el control centralizado del plano de control, mejorando escalabilidad (es mucho más fácil controlar todo desde un punto centralizado que de muchos puntos pequeños en la red) y adaptación de la red. Aparte de esto, centralizar todo a un solo punto de control facilita la visibilidad de la red y su programabilidad, facilita la innovación (por la programabilidad) y es más eficiente en el uso de recursos (un solo nodo comparado a muchos nodos).

Sin embargo, a la hora de utilizar SDN es importante tener en cuenta que a pesar de que tiene un equipo detrás que trata de mejorar contantemente de igual manera todas sus limitaciones ya que al inicio puede ser más compleja, necesita contar con una infraestructura de red compatible que pueden generar costos adicionales si se implementa a una red antigua que necesite modificaciones, su centralización del control puede crear un punto único de falla aumentando la superficie de ataque potencial y la programabilidad de la red puede abrir nuevas vulnerabilidades si no se implementan medidas de seguridad adecuadas.

## 2.	Metodología:

Para empezar con la instalación de la máquina virtual para iniciar todo este proyecto, se escoge VirtualBox como el motor basado en Ubuntu 20.04, este se instala para empezar descargando tanto la imagen de disco de Ubuntu (formato .iso) como el ejecutable de instalación de VirtualBox, se ejecuta el instalador como cualquier otro y, ya con esto, se procede a la instalación del sistema operativo en sí, lo cual se procede a hacer con las herramientas automáticas del VirtualBox (se le asigna por defecto 1GB RAM y 8GB en disco).

Gracias a que Mininet permite la entrada de programación por Python, descargaremos algunas topologías de ejemplo que descomprimimos en el directorio “topo” de “project-1” 

## 3.	Resultados:

![image](https://github.com/Sebas0990/wiki-redes/assets/84819474/05937b1c-09b5-4c18-b84a-8a1b8ebbf24a)

![image](https://github.com/Sebas0990/wiki-redes/assets/84819474/15d171b2-d472-40b4-8eee-48896734e38c)

## 4.	Conclusiones:

Para concluir, nos gustaría empezar diciendo que el uso de SDN y de la mininet para nuestro proyecto final acelero mucho algunos procesos que usualmente tomarían más tiempo y, aunque al principio nos generó más problemas de los que solucionó y nos generó muchas más dudas de las que tendríamos de no haberlo aplicado, a largo plazo fue un gran beneficio. Mininet para empezar porque da muchas más libertades y funcionalidades que Packet Tracer, y el protocolo SDN porque, como se dice en el escrito, facilita mucho después la configuración de los demás sistemas e interfaces. Junto con todo esto, se logró ver el beneficio de una máquina virtual (Virtual Machine o VM) para simular de mejor forma una red, con más facilidad y más seguridad que simular directamente en el computador principal.


## 5.	Bibliografía: 

[1].	 H. Othman S, Z. Zahriladha, I. Mahamod, S. Mohammed Mudhafar, A. Sameer y A. Hussein. "A comprehensive survey: Benefits, services, recent works, challenges, security, and use cases for SDN-VANET". IEEE Xplore. https://ieeexplore.ieee.org/abstract/document/9088232/ (accedido el 14 de mayo de 2023).

[2].	 A. Panda, W. Zheng, X. Hu, A. Krishnamurthy y S. Shenker. "SCL: Simplifying distributed SDN control planes". USENIX | The Advanced Computing Systems Association. https://www.usenix.org/system/files/conference/nsdi17/nsdi17-panda-aurojit-scl.pdf (accedido el 14 de mayo de 2023).

[3].	R. Amin, M. Reisslein and N. Shah, "Hybrid SDN Networks: A Survey of Existing Approaches," in IEEE Communications Surveys & Tutorials, vol. 20, no. 4, pp. 3259-3306, Fourthquarter 2018, doi: 10.1109/COMST.2018.2837161. (accedido el 16 de mayo de 2023).

[4].	M. S. Elsayed, N. -A. Le-Khac and A. D. Jurcut, "InSDN: A Novel SDN Intrusion Dataset," in IEEE Access, vol. 8, pp. 165263-165284, 2020, doi: 10.1109/ACCESS.2020.3022633. (accedido el 16 de mayo de 2023).

[5].	 N. Yahdiyani, A. Muna, S. Nurjanah, and S. wahyuni, “Peran Kepemimpinan Kepala Sekolah dalam Meningkatkan Kualitas Peserta didik di SDN Martapuro 2 Kabupaten Pasuruan”, Edupsycouns, vol. 2, no. 1, pp. 327-336, Apr. 2020. (accedido el 14 de mayo de 2023).

