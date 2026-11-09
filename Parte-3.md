## Parte 3: Pruebas y verificaciones técnicas

En esta sección verificaremos cada uno de los servicios configurados en el laboratorio final, donde se explicara el proceso de la verificación y se mostrará con capturas la evidencia de que efectivamente cada servicio funciona correctamente.


***


### PRUEBA 1: Asignación Dinámica IPv6 (SLAAC y Stateless DHCPv6) y Resolución DNS

En esta prueba queremos comprobar que los terminales de usuarios final en ambas sedes generen su direccion IPv6 global unicast de manera automatica usando SLAAC, ya que en la configuracion de las subinterfaces de R1_BOG y las SVIs del multilayer switch se activo `ipv6 nd other-config-flag`. Ademas, queremos ver que puedan adquirir la direccion del servidor DNS 20001:1200:EC15:1::11 y el sufijo de dominio jebmlfbpjdor.net dados por el servicio DHCPv6 stateless configurado en los gateways.

Primero entraremos al PC3 en IP configuration, aquí observamos cómo al tener la IPv6 Configuration en automatiaca, la IPv6 pertenece al prefijo de Bogotá VLAN 51, la default gateway es la dirección link-local asignada en la subinterfaz del router y muestra la direccion del DNS server:

<img width="1625" height="661" alt="image" src="https://github.com/user-attachments/assets/d8f49aa2-e081-4cb3-b534-f4d6d36d888f" />

Ahora, si ejecutamos ipconfig /all en el command prompt del PC3, debera aparecer el listado con el Connection-specific DNS suffix con el valor jebmlfbpjdor.net : 

<img width="770" height="530" alt="image" src="https://github.com/user-attachments/assets/fbc3adae-c4f1-49d4-b5bb-c5fd389a4d44" />


Una vez hecho esto, repetimos el mismo proceso pero en la PC6 para verificar estas funcionalidades en la otra sede (Madrid):

<img width="1600" height="662" alt="image" src="https://github.com/user-attachments/assets/018208a0-fa8c-4e24-9bc1-8652910be43f" />

<img width="672" height="533" alt="image" src="https://github.com/user-attachments/assets/99013181-5e84-4e8b-b25d-7fd7ac3dfad8" />


***
