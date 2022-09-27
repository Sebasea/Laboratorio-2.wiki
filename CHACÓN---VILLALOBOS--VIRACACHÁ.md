# CABLEADO ESTRUCTURADO - VLANs 

## [Archivo Packet Tracer](https://unisabanaedu-my.sharepoint.com/:u:/r/personal/juanvirsu_unisabana_edu_co/Documents/Laboratorio%20Redes%202.pkt?csf=1&web=1&e=ECRlaj)

## [Video explicativo Packet Tracer](https://unisabanaedu-my.sharepoint.com/:v:/g/personal/marianachca_unisabana_edu_co/EYbLnZ-chvtGu4NPLISE9pQBaATouKYJ9MGc0WFZYtXAaw?e=OBXDLM)


## Desarrollo (PROCEDIMIENTO, RESULTADOS Y ANÁLISIS) 

### Procedimiento
 
En primer lugar se montó la topología lógica ubicando los dispositivos de red (Switches, PCs y Router) y se realizaron las conexiones indicadas en la sala de interconexión. Para esto se dividieron los switches en 3 racks diferentes y a cada uno se le asigno un Patch Panel que permite organizar el cableado entre dispositivos realizando interconexiones faciles de modificar. A partir de esta topología, se configuraron los dispositivos por la terminal.

![WhatsApp Image 2022-09-25 at 10 15 26 PM](https://user-images.githubusercontent.com/78554835/192187057-eee4e597-d50d-4473-aaec-49c1c65a669e.jpeg)


**Switches**

Para los switches fueron asignados de igual manera el host name, la co


**Router**

Al router se le asigno un Host name, una contraseña y un banner. Seguido de esto se asignaron las direcciones IP del default gateway de las interfaces FastEthernet y la encapsulación de datos.


**PCs**

Por último en la pestaña de desktop, en la opción IP config se le asignaron a cada PC la dirección IP, la máscara de subred y la default gateway.


### Resultados

**Creación y configuración de las redes VLAN**  

Conectividad entre PCs pertenecientes a la misma VLAN:

Para realizar la verficación de la existencia de las VLAN se utilizó el comando "show vlan" y se comprobó que fueron configuradas correctamente.

SWITCH 1

![WhatsApp Image 2022-09-25 at 9 11 17 PM](https://user-images.githubusercontent.com/78554835/192180678-54574724-0b98-48cf-91cf-e3d085ccabf7.jpeg)


SWITCH 2

![WhatsApp Image 2022-09-25 at 9 11 42 PM](https://user-images.githubusercontent.com/78554835/192180692-a7c66a12-c103-4584-ac43-138ca8a169a8.jpeg)


SWITCH 3

![WhatsApp Image 2022-09-25 at 9 12 33 PM](https://user-images.githubusercontent.com/78554835/192180695-0b0b1ed5-570a-4f98-a05d-fc9e2f537775.jpeg)



** Conectivdad de computador 1 a vlan 30 IP PC4**

![WhatsApp Image 2022-09-25 at 9 04 33 PM](https://user-images.githubusercontent.com/78554835/192179947-a295740d-81fd-4c15-bd6c-43785e224b17.jpeg)

**Conectividad de computador 2 a vlan 15 IP PC5**

![WhatsApp Image 2022-09-25 at 9 04 33 PM](https://user-images.githubusercontent.com/78554835/192180085-5ca6fafd-c67c-471b-8ded-fc96b6dc81f8.jpeg)

**Conectividad de computador 3 a vlan 10 IP PC6**

![WhatsApp Image 2022-09-25 at 9 04 33 PM](https://user-images.githubusercontent.com/78554835/192180157-b1f17ad4-fcbd-4d29-84a3-e1ad9a85721a.jpeg)

**Verificación del protocolo STP**

SWITCH 1

![image](https://user-images.githubusercontent.com/78554835/192382063-4b28b324-e39e-4b30-8e66-f6f42103ad85.png)

SWITCH 2

![image](https://user-images.githubusercontent.com/78554835/192382135-b7e12e8d-3f8f-4fc5-83a8-9c2b66e894f8.png)

SWITCH 3

![image](https://user-images.githubusercontent.com/78554835/192382181-671097a5-c8e7-447f-a29a-b5211baa3bbc.png)


**Realización de Telnet desde un PC a los demás switches y al router**

Telnet desde un PC al swith 1

![WhatsApp Image 2022-09-25 at 9 48 08 PM](https://user-images.githubusercontent.com/78554835/192185002-25ec141d-9993-4180-836d-587635c6b416.jpeg)

 Telnet desde un PC al swith 2

![WhatsApp Image 2022-09-25 at 9 49 20 PM](https://user-images.githubusercontent.com/78554835/192185061-a66ee71f-8061-40e0-af07-e4f87533c918.jpeg)


 Telnet desde un Pc al swith 3

![WhatsApp Image 2022-09-25 at 9 50 05 PM](https://user-images.githubusercontent.com/78554835/192185152-3d897ed1-6c6b-4b4d-9c10-8b856601ad31.jpeg)

 Telnet desde un PC al router

![WhatsApp Image 2022-09-25 at 9 51 09 PM](https://user-images.githubusercontent.com/78554835/192185357-26d30727-8d31-4ddd-9c26-fa8fc97d1034.jpeg)


**Tráfico generado al verificar conectividad de un PC a otro protocolo STP**

![WhatsApp Image 2022-09-25 at 9 56 26 PM](https://user-images.githubusercontent.com/78554835/192185577-0d596edc-7178-40fc-bbaa-dcd50d7d0bab.jpeg)

**Tráfico generado al verificar conectividad de un PC al gateway protocolo STP**

![WhatsApp Image 2022-09-25 at 9 58 09 PM](https://user-images.githubusercontent.com/78554835/192185730-53048cd0-59a5-4d23-8508-1c14c03763ea.jpeg)

**Tráfico generado al verificar conectividad entre dos PCs pertenecientes a VLANs distintas Protocolo STP**


![WhatsApp Image 2022-09-25 at 10 01 28 PM](https://user-images.githubusercontent.com/78554835/192185827-e36e0976-3c31-4987-94c7-fb9675b021c5.jpeg)

![WhatsApp Image 2022-09-25 at 10 01 48 PM](https://user-images.githubusercontent.com/78554835/192185834-5ac9c056-c76a-47ed-bdb0-e1d2596d0203.jpeg)

![WhatsApp Image 2022-09-25 at 10 02 03 PM](https://user-images.githubusercontent.com/78554835/192185877-6c98442e-e0bf-4f87-a661-4fe54422c073.jpeg)



### Análisis

**Conexión de los PCs con su puerta de enlace y conectividad con PCs pertenecientes a VLANs distintas:**

Para la verificación de la conectividad entre las PCs pertenencientes a la misma VLAN se utilizó el comando "ping "ip"" y se comprobó que existe una conexión se configuró una subinterfaz en el router para cada VLAN cuya dirección fue la asignada en los disntintos computadores. Una de las principakes razones por las que no puede haber conectividad entre PCs es pertenencientes a VLANS distintas es por una mala configuración de los default gateways o el router.

![WhatsApp Image 2022-09-25 at 9 38 37 PM](https://user-images.githubusercontent.com/78554835/192184158-086b963d-ab20-4bec-b120-f7e45954a976.jpeg)


**Problemas de conectividad:**

La conexión entre el switch y el router se había echo en una interfaz del router que no estaba configurada con una VLAN, en este caso la VLAN nativa por lo que se cambió la conexión a la puerta de enlace que tiene la interfaz a la VLAN nativa y así pudiera permitir la conectividad entre PCs que se encuentran en VLANs diferentes.

**Conexión no funciona:**

![WhatsApp Image 2022-09-25 at 9 39 13 PM](https://user-images.githubusercontent.com/78554835/192184227-4a981c74-01bb-4563-a906-50b4e19ddcb0.jpeg)

Corrección y verificación de conectividad entre PCs pertenecientes a VLANs distintas. 

![WhatsApp Image 2022-09-25 at 9 39 30 PM (1)](https://user-images.githubusercontent.com/78554835/192184442-637bafab-25a9-4d81-8820-df9ac6e4b27f.jpeg)

**Protocolo STP:**
El protocolo de spanning tree se genera automaticamente, sin embargo, es necesario verificar que switch fue asignado como puente raíz. Para esto se utilizó el comando "show spanning-tree" el cual nos muestra la prioridad y la dirección MAC del switch seleccionado. Ya que en este caso no estamos analizando el protocolo respecto a las vlans y todos los switches mostraron la misma prioridad, fue necesario guiarnos por la dirección MAC concluyendo que el switch 3 tenía la menor siendo así el puente raíz.

**Telnet:**
Para verificar la posibilidad de realizar el telnet desde un PC a otros Switches o El router, se debe usar el comando "telnet" junto a la dirección IP (Internet Protocol) ya sea del router o un switch, y se usa generalmente para acceder a otra maquina y manejarla de forma correcta.[3]

**Trafico:**
Para verificar el trafico generado en la red entre un PC y el Gateway, se evidencio que realiza envíos por medio de los dispositivos hasta finalmente llegar a su destinatario  y de igual forma sucede para realizar el mismo proceso entre 2 PC's de diferente VLAN's.

## Conclusiones
En conclusión, se realizó la practica de laboratorio empleando conceptos de Redes de área local para así poder hacer la creación de la red local, pudiendo configurar switches, pc's, VLAN's, etc. A pesar de algunos desafíos enfrentados durante la practica como el bucle entre switches, se encontró una solución efectiva y finalmente creamos la red de área local con su respectiva configuración y simulación.


## Desafíos

Al momento de configurar las VLANs no se tuvo en cuenta la configuración de la VLAN nativa lo que produjo problemas a la hora de configurar los switches.

Se hicieron 2 conexiones distintas entre el switch central y los demás lo que creo un bucle.

# REFERENCIAS

1] Sanchez, D. (2022, 29 julio). ¿Qué es un Panel de Parcheo en Cableado Estructurado y Para Qué Sirve? Recuperado 25 de septiembre de 2022, de https://info.ita.tech/blog/que-es-un-panel-de-parcheo-en-cableado-estructurado

[2] Walton, A. (2018, 15 febrero). Funcionamiento del Protocolo de Árbol de Expansión (STP). CCNA desde Cero. Recuperado 26 de septiembre de 2022, de https://ccnadesdecero.es/protocolo-arbol-expansion-stp/#4_STA_Puente_raiz

[3]Telnet: ¿qué es y cómo se activa? (n.d.). IONOS Digital Guide. Recuperado Septiembre 26, 2022, de https://www.ionos.es/digitalguide/servidores/herramientas/telnet-el-protocolo-para-cualquier-plataforma/

‌