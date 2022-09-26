# CABLEADO ESTRUCTURADO -LANs

## Archivo Packet Tracer


## Desarrollo (PROCEDIMIENTO, RESULTADOS Y ANÁLISIS) 

### Procedimiento
 
En primer lugar se montó la topología lógica ubicando los dispositivos de red (Switches, PCs y Router) y se realizaron las conexiones indicadas en la sala de interconexión. Para esto se dividieron los switches en 3 racks diferentes y a cada uno se le asigno un Patch Panel que permite organizar el cableado entre dispositivos realizando interconexiones faciles de modificar. A partir de esta topología, se configuraron los dispositivos por la terminal.

**Switches**

Para los switches fueron asignados de igual manera el host name, la co


**Router**
Al router se le asigno un Host name, una contraseña y un banner. Seguido de esto se asignaron las direcciones IP del default gateway de las interfaces FastEthernet y la encapsulación de datos.


**PCs**

Por último en la pestaña de desktop, en la opción IP config se le asignaron a cada PC la dirección IP, la máscara de subred y la default gateway.


### Resultados

**Creación y configuración de las redes VLAN**  

SWITCH 1

![WhatsApp Image 2022-09-25 at 9 11 17 PM](https://user-images.githubusercontent.com/78554835/192180678-54574724-0b98-48cf-91cf-e3d085ccabf7.jpeg)


SWITCH 2

![WhatsApp Image 2022-09-25 at 9 11 42 PM](https://user-images.githubusercontent.com/78554835/192180692-a7c66a12-c103-4584-ac43-138ca8a169a8.jpeg)


SWITCH 3

![WhatsApp Image 2022-09-25 at 9 12 33 PM](https://user-images.githubusercontent.com/78554835/192180695-0b0b1ed5-570a-4f98-a05d-fc9e2f537775.jpeg)



** Conectivdad de computador 1 a vlan 30 IP PC4** ping "ip"

![WhatsApp Image 2022-09-25 at 9 04 33 PM](https://user-images.githubusercontent.com/78554835/192179947-a295740d-81fd-4c15-bd6c-43785e224b17.jpeg)

**Conectividad de computador 2 a vlan 15 IP PC5**

![WhatsApp Image 2022-09-25 at 9 04 33 PM](https://user-images.githubusercontent.com/78554835/192180085-5ca6fafd-c67c-471b-8ded-fc96b6dc81f8.jpeg)

**Conectividad de computador 3 a vlan 10 IP PC6**

![WhatsApp Image 2022-09-25 at 9 04 33 PM](https://user-images.githubusercontent.com/78554835/192180157-b1f17ad4-fcbd-4d29-84a3-e1ad9a85721a.jpeg)

### Análisis



## Conclusiones



## Desafíos

Al momento de configurar las VLANs no se tuvo en cuenta la configuración de la VLAN nativa lo que produjo problemas a la hora de configurar los switches.

Se hicieron 2 conexiones distintas entre el switch central y los demás lo que creo un bucle.

# REFERENCIAS

Sanchez, D. (2022, 29 julio). ¿Qué es un Panel de Parcheo en Cableado Estructurado y Para Qué Sirve? Recuperado 25 de septiembre de 2022, de https://info.ita.tech/blog/que-es-un-panel-de-parcheo-en-cableado-estructurado
