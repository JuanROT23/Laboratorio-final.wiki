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

### Prueba 2: Enrutamiento WAN y Convergencia de Internet (EIGRP / OSPF y Redistribución mutua)

Para esta prueba queremos verificar la convergencia completa del nucelo de transporte IPv4 del proveedor de internet, es decir, para ISP_BOG, ISP_NET, ISP_FL e ISP_ESP. Para esto, debemos comprobar lo siguiente:

* EIGRP mantenga adyacencias activas entre ISP_BOG, ISP_NET e ISP_ESP

* OPSFv2 mantenga adyacencias completas en ISP_FL con sus vecinos

* La redistribución mutua en los routers de frontera (ISP_BOG e ISP_ESP) inyecte las rutas EIGRP en OSPF y las rutas OSPF en EIGRP, permitiendo que cualquier router del ISP alcance todas las subredes de tránsito /30 del bloque `86.106.81.0/24`.   

**A. Verificar adyacencias de vecinos:**

Aplicaremos en modo privilegiado en ISP_BOG -> pestaña CLI los siguientes comandos:

`show ip eigrp neighbors`
`show ip ospf neighbor`

<img width="626" height="167" alt="image" src="https://github.com/user-attachments/assets/210c9ad7-8bb9-473c-b069-40ff3e1a6c23" />

Verificamos que EIGRP se ve como vecino a ISP_NET (86.106.81.6), y en OSPF a ISP_FL (86.106.81.10) en estado FULL

Haremos lo mismo en el router IPS_ESP:

<img width="632" height="170" alt="image" src="https://github.com/user-attachments/assets/bdcf40cc-f318-4a22-a428-c52679c724b8" />

Asi, confirmamos adyacencia EIGRP con ISP_NET (86.106.81.17) y adyacencia OSPF con ISP_FL (86.106.81.21)

**B. Verificar la Tabla de Enrutamiento y Redistribución**

Ejecutaremos `show ip route` en ISP_BOG y ISP_ESP.

ISP_BOG:

<img width="622" height="183" alt="image" src="https://github.com/user-attachments/assets/55987e49-5d53-47be-b871-73caa009ecb7" />

ISP_ESP:

<img width="620" height="182" alt="image" src="https://github.com/user-attachments/assets/5b8ef0a5-943b-42cc-b449-95ee05fb2370" />

Validamos que conoce toda la malla 86.106.81.0/24, en particular la red 86.106.81.0/30 del extremo opuesto (Bogotá)

**C. Prueba de Conectividad Extremo a Extremo en la WAN IPv4**

Para esta prueba, ejecutaremos `ping 86.106.81.26` desde la CLI de R1_BOG para la interfaz serial publica de R2_ESP:

<img width="602" height="102" alt="image" src="https://github.com/user-attachments/assets/54746c64-aa89-4333-b1cf-58fe8a8bac26" />

Demostramos que las rutas por defecto corporativas y el enrutamiento interno de los ISPs entregan el trafico sin perdidas.

***

### Prueba 3: Verificación del Túnel 6in4 (Encapsulación IPv6 sobre IPv4 en Simulación)

En esta prueba queremos verificar que la técnica de migración Túnel manual IPv6 sobre IPv4 funciona de forma transparente a través del núcleo público de internet.

Para esta prueba generaremos trafico ICMPv6 entre dos terminales de sedes opuestas. Usando el modo simulación de Cisco Packet Traceer, capturaremos el paquete a su paso por un router intermedio del proveedor.

Primero generaremos trafico desde el PC7 hacia la dirección IPv6 del servidor Web Con el modo simulación encendido y con ICMP e ICMPv6 activado:

<img width="542" height="390" alt="image" src="https://github.com/user-attachments/assets/015f6774-a687-4e06-a799-4e77a8ad1ee4" />

<img width="1682" height="673" alt="image" src="https://github.com/user-attachments/assets/b4342c62-e960-4c78-92a0-70b1e50a1920" />

Inspeccionamos la PDU en tránsito sobre el enrutador del proveedor ISP_ESP:

<img width="580" height="585" alt="image" src="https://github.com/user-attachments/assets/718edfc9-f87d-4ca1-8a09-f10c09a0fd3d" />

Con esto verificamos la operatividad del tunel y la seguridad de la infraestructura:


* Con el encabezado evidenciamos la criptografía aplicada usando cifrado simetrico con AES-256, respaldadas por el identificador de seguridad 343492053 y la secuancia anti repeticion.

* La información del túnel viaja dentro del ENCRYPTED DATA, haciendo que ningun intermediario de la red publica acceda a las direcciones internas o el contenido de las comunicaciones entre Bogotá y Madrid


***

### Prueba 4: Resolución de Nombres (DNS) y Acceso Web Diferenciado (HTTP vs. HTTPS) con Filtros ACL

En esta prueba queremos validar el funcionamiento del servicio DNS (resolucion de nombres) y la efectividad de las listas de control de acceso (ACLs) aplicadas para el trafico hacia el servidor web. 

¿Qué se debe observar?:

* Al escribir la URL `jebmlfbpjdor.net` en el navegador de cualquier PC, el servidor DNS (2001:1200:EC15:1::11) resuelve el registro AAAA devolviendo la dirección IPv6 del servidor web.

**Para el control de Acceso por Sede y VLAN:**

* Intranet Madrid / VLAN 51 Guest (PC5): Debe permitir el acceso web por HTTP (puerto 80), pero la ACL ACL_GUEST_WEB debe bloquear el acceso por HTTPS (puerto 443) generando Request Timeout.

* Intranet Madrid / VLAN 52 Internal (PC6): La ACL ACL_EMPRESA_WEB debe permitir el acceso seguro por HTTPS (puerto 443) y bloquear el acceso inseguro por HTTP (puerto 80).

* Intranet Bogotá / VLAN 51 Guest (PC1): Debe acceder únicamente por HTTP (puerto 80); el acceso por HTTPS (puerto 443) debe ser denegado por la ACL local.

* Intranet Bogotá / VLAN 52 Internal (PC2): Debe acceder por HTTPS (puerto 443) hacia la web personalizada.



Para la resolucion del DNS con las ACLs esto, probaremos desde la PC5 (VLAN 51 Guest - Madrid). Primero en el web browser escribiremos `http://jebmlfbpjdor.net`, Con esto obtenemos "Welcome to Cisco Packet Tracer. This is our final lab. We are the team number 5"

<img width="1195" height="436" alt="image" src="https://github.com/user-attachments/assets/79f2cc91-d100-4a30-8100-56ed0eb3df94" />

Ahora, en el mismo navegador cambiaremos la URL a `https://jebmlfbpjdor.net`. Debemos obtener el mensaje Request Timeout, confirmando que la ACL bloqueo el puerto 443

<img width="1193" height="363" alt="image" src="https://github.com/user-attachments/assets/5eb26445-b25b-49d0-ae7f-ffb2f490b70f" />

Ahora probaremos desde la PC6 realizando el mismo proceso. La diferencia es que en este PC si es posible resolver la peticion HTTPs pues la ACLs lo permite:

<img width="1187" height="451" alt="image" src="https://github.com/user-attachments/assets/1f082c40-e1ca-446b-8101-2c5688c26a33" />

<img width="1197" height="327" alt="image" src="https://github.com/user-attachments/assets/2257ab5f-45d6-458f-894a-c3321ba01bc2" />

### Prueba 5: Resolución de Nombres y Servicio Web (HTTP vs. HTTPS con Filtros ACL por Sede)

En esta prueba validamos que el servidor DNS de la DMZ resuelva correctamente nuestro dominio corporativo `jebmlfbpjdor.net` mediante su registro IPv6 (tipo AAAA) hacia la dirección `2001:1200:EC15:1::10`, y comprobamos que las listas de control de acceso (`ACL_GUEST_WEB` y `ACL_EMPRESA_WEB`) filtren los puertos 80 (HTTP) y 443 (HTTPS) según el rol de cada usuario en Bogotá y Madrid.

<img width="702" height="587" alt="dns" src="https://github.com/user-attachments/assets/86dc99e3-a1eb-4432-b28a-960d056e9672" />

#### 5.1. Validación en la Intranet Bogotá (PC1 vs. PC2)

* **Usuario Invitado (PC1 - VLAN 51 Guest):** Al ingresar desde el navegador a `http://jebmlfbpjdor.net` (puerto 80), el DNS traduce el dominio y el router `R1_BOG` permite el paso hacia la DMZ mostrando la página de nuestro Equipo 5. Sin embargo, al intentar entrar con `https://jebmlfbpjdor.net` (puerto 443), la subinterfaz `fa0/1.51` aplica la regla `deny tcp any host 2001:1200:EC15:1::10 eq 443` de la lista `ACL_GUEST_WEB` y bloquea la petición mostrando *Request Timeout*.

<img width="702" height="587" alt="pc1 http" src="https://github.com/user-attachments/assets/623e8f52-cb8c-4f2c-8247-5a91ac8f56c2" />

<img width="702" height="587" alt="pc1 https" src="https://github.com/user-attachments/assets/b4b5019a-c2d6-4a9b-895d-73baf6de9ad4" />

* **Usuario Corporativo (PC2 - VLAN 52 Internal):** Al revés que en la red de invitados, cuando entramos desde `PC2` usando el protocolo seguro `https://jebmlfbpjdor.net` (puerto 443), la página carga sin inconvenientes. Si intentamos entrar por texto plano con `http://jebmlfbpjdor.net` (puerto 80), la lista `ACL_EMPRESA_WEB` en `fa0/1.52` descarta los paquetes para obligar a los empleados a navegar de forma cifrada.

<img width="702" height="594" alt="pc2 https" src="https://github.com/user-attachments/assets/aac29fad-d303-4698-b41f-9109024915fb" />
