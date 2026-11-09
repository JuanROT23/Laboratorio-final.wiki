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

En esta prueba validamos que el servidor DNS de la DMZ resuelva correctamente nuestro dominio corporativo `jebmlfbpjdor.net` mediante su registro IPv6 (tipo AAAA) hacia la dirección `2001:1200:EC15:1::10`, y comprobamos que las listas de control de acceso (`ACL_GUEST_WEB` y `ACL_EMPRESA_WEB`) filtren los puertos 80 (HTTP) y 443 (HTTPS) según el rol de cada usuario en Bogotá y Madrid [9,10].

<img width="702" height="587" alt="dns" src="https://github.com/user-attachments/assets/86dc99e3-a1eb-4432-b28a-960d056e9672" />

***

#### 5.1. Validación en la Intranet Bogotá (PC1 vs. PC2)

* **Usuario Invitado (PC1 - VLAN 51 Guest):** Al ingresar desde el navegador a `http://jebmlfbpjdor.net` (puerto 80), el DNS traduce el dominio y el router `R1_BOG` permite el paso hacia la DMZ mostrando la página de nuestro Equipo 5. Sin embargo, al intentar entrar con `https://jebmlfbpjdor.net` (puerto 443), la subinterfaz `fa0/1.51` aplica la regla `deny tcp any host 2001:1200:EC15:1::10 eq 443` de la lista `ACL_GUEST_WEB` y bloquea la petición mostrando *Request Timeout* [15].

<img width="702" height="587" alt="pc1 http" src="https://github.com/user-attachments/assets/623e8f52-cb8c-4f2c-8247-5a91ac8f56c2" />

<img width="702" height="587" alt="pc1 https" src="https://github.com/user-attachments/assets/b4b5019a-c2d6-4a9b-895d-73baf6de9ad4" />

* **Usuario Corporativo (PC2 - VLAN 52 Internal):** Al revés que en la red de invitados, cuando entramos desde `PC2` usando el protocolo seguro `https://jebmlfbpjdor.net` (puerto 443), la página carga sin inconvenientes. Si intentamos entrar por texto plano con `http://jebmlfbpjdor.net` (puerto 80), la lista `ACL_EMPRESA_WEB` en `fa0/1.52` descarta los paquetes para obligar a los empleados a navegar de forma cifrada [9].

<img width="702" height="594" alt="pc2 https" src="https://github.com/user-attachments/assets/aac29fad-d303-4698-b41f-9109024915fb" />

#### 5.2. Validación en la Intranet Madrid (PC5 vs. PC6)

En la sede de Madrid las ACLs están aplicadas en las interfaces virtuales (SVI) del **Multilayer Switch 3650**, filtrando los paquetes antes de que salgan hacia `R2_ESP` y el túnel WAN:
* **Usuario Invitado (PC5 - VLAN 51 Guest):** Al probar `https://jebmlfbpjdor.net` (puerto 443), la interfaz `vlan51` bloquea la solicitud devolviendo *Request Timeout*, mientras que por `http://jebmlfbpjdor.net` (puerto 80) el tráfico cruza el túnel IPsec hasta la DMZ en Bogotá y carga la página web [10].

<img width="702" height="594" alt="pc5 https" src="https://github.com/user-attachments/assets/31d535db-fe85-4176-8d8d-fc36b81683a3" />

<img width="702" height="594" alt="pc5 http" src="https://github.com/user-attachments/assets/aa0cceae-1b73-4e00-824d-0e53029ea446" />

* **Usuario Corporativo (PC6 - VLAN 52 Internal):** Desde `PC6` comprobamos que el acceso por `https://jebmlfbpjdor.net` (puerto 443) funciona correctamente a través del túnel intercontinental, mientras que el puerto 80 queda restringido en la entrada de la `vlan52` [10, 15].

<img width="702" height="594" alt="pc6 https" src="https://github.com/user-attachments/assets/009b2d46-92da-4fcb-ab4d-5b102ae7be63" />

***

### Prueba 6: Gestión SNMP y Restricción por Listas de Acceso (Operaciones Get/Set válidas vs. denegadas)

Para verificar la gestión de red utilizamos el *MIB Browser* consultando y modificando la variable **sysName** (OID `.1.3.6.1.2.1.1.5.0`), que almacena el nombre de host del router dentro de la rama `mib-2 -> system` [15].

#### 6.1. Flujo bidireccional de paquetes SNMP en el Simulador

A diferencia de otros servicios que usan TCP, SNMP trabaja sobre **UDP** enviando las peticiones al **puerto 161** del dispositivo gestionado. Al activar el modo **Simulation** con el filtro **SNMP** en Packet Tracer, comprobamos el intercambio bidireccional:

1. **Solicitud (Ida):** Cuando un PC de la VLAN 52 (Internal) ejecuta un comando `Get` o `Set`, genera una PDU SNMP con la comunidad correspondiente (`lecturaBOG`/`escrituraBOG` o `lecturaMAD`/`escrituraMAD`) y el OID `.1.3.6.1.2.1.1.5.0`. Este mensaje se encapsula en Capa 4 dentro de un datagrama UDP con puerto destino **161** y viaja hacia la IP del router de su sede.

2. **Respuesta (Vuelta):** Una vez que el paquete supera la ACL de entrada en la interfaz del gateway, el agente SNMP del router valida los permisos de la comunidad (RO para lectura, RW para escritura), lee o actualiza la variable `sysName` en memoria y responde enviando un paquete UDP **GetResponse** desde el puerto origen **161** de regreso hacia el PC con el valor en formato *OctetString* [9,10,15].

<img width="2559" height="1049" alt="Screenshot 2026-11-08 235739" src="https://github.com/user-attachments/assets/ee122db6-c66f-48eb-9026-626a4c1fec7f" />

#### 6.2. Operaciones válidas vs. denegadas en Bogotá (PC2 vs. PC1)
* **Gestión permitida desde VLAN 52 Internal (PC2):** Apuntando al gateway `2001:1200:EA15:52::1`, ejecutamos tanto `Get` como `Set` sobre el OID `.1.3.6.1.2.1.1.5.0`. Como la lista `ACL_EMPRESA_WEB` permite el tráfico UDP 161 hacia el propio router de Bogotá, `R1_BOG` responde devolviendo el valor `R1_BOG`.
* **Gestión bloqueada desde VLAN 51 Guest (PC1):** Al intentar el mismo `Get` desde `PC1`, el paquete es descartado en la entrada de la subinterfaz `fa0/1.51` por la instrucción `deny udp any any eq 161` de `ACL_GUEST_WEB`, generando el mensaje `SNMP request timed out` aunque se ingresen las comunidades correctas [15].

<img width="1026" height="722" alt="pc2 get" src="https://github.com/user-attachments/assets/e3a72783-d443-4d4d-8d64-245885ef5eaa" />

<img width="1026" height="722" alt="pc2 set" src="https://github.com/user-attachments/assets/9964dcf6-2557-48f2-84ef-434b4b6a3af1" />

<img width="1026" height="720" alt="pc1 error" src="https://github.com/user-attachments/assets/80821da0-174c-4e47-82f2-0b12f73c20d7" />

#### 6.3. Operaciones válidas vs. denegadas en Madrid y bloqueo inter-sede (PC6, PC5 y Túnel)

* **Gestión en Madrid (PC6 vs. PC5):** Desde `PC6` (VLAN 52 Internal) consultamos la interfaz `2001:1200:ED25:1::1` de `R2_ESP` obteniendo respuesta inmediata con el valor `R2_ESP`. En cambio, al lanzar la consulta desde `PC5` (VLAN 51 Guest), el Multilayer Switch filtra el paquete UDP 161 en la entrada de la `vlan51` y la solicitud expira por *timeout*.

* **Bloqueo de gestión cruzada por el túnel:** También verificamos que un empleado de Bogotá (`PC2`) no pueda administrar el router de Madrid apuntando a la dirección del extremo del túnel (`2001:1200:EC15:FF::2`), ya que la regla `deny udp any 2001:1200:EC15::/48 eq 161` en `ACL_EMPRESA_WEB` detiene el paquete en Bogotá [9, 15].

<img width="1026" height="722" alt="Screenshot 2026-11-08 234847" src="https://github.com/user-attachments/assets/59492b65-b6f0-40fb-9217-3aa18ee1df0b" />

<img width="1027" height="722" alt="Screenshot 2026-11-08 235011" src="https://github.com/user-attachments/assets/35b78ff5-9674-4db7-a3c2-323d45d03d68" />

<img width="1024" height="722" alt="Screenshot 2026-11-08 235107" src="https://github.com/user-attachments/assets/2d1351b2-9736-4c00-aa36-903a32458146" />

***

### Prueba 7: Flujo Bidireccional de la Solución IoT (Beacon BLE → Tracker App → Relay → Dashboard)

En esta última prueba evaluamos de principio a fin el recorrido de los paquetes de localización de empleados, desde que se originan por Bluetooth en Bogotá hasta que se visualizan y generan alertas en Madrid, analizando cómo interactúan los sockets TCP, el túnel IPv6 sobre IPv4 y el cifrado IPsec.

#### 7.1. Ejecución en tiempo real entre los 4 nodos y generación de alertas

Al iniciar simultáneamente los scripts en los cuatro dispositivos comprobamos la sincronización completa del sistema:

1. El **Beacon Employee** actualiza cada segundo la coordenada $(X, Y)$ dentro del edificio (0 a 100 m) y emite por BLE la cadena `EMP-005;X;Y` [12].

2. La **Tracker App en PC4** (VLAN 52 de Bogotá) captura la trama Bluetooth, le añade el estado físico (`En reposo`, `En movimiento` o `Alta actividad`) y la transmite por su socket cliente TCP al **puerto 5000** del servidor en la DMZ (`2001:1200:EC15:1::12`)[11,13].

3. El **Tracker Relay en el Tracker_Server** (DMZ) recibe la línea por el puerto 5000 y la reenvía inmediatamente a través del socket activo en el **puerto 6000** hacia el cliente conectado en Madrid.

4. El **Tracker Dashboard en PC7** (VLAN 52 de Madrid) recibe el flujo desde el puerto 6000, muestra en consola la posición y estado del empleado en tiempo real y dispara las alertas automáticas cuando detecta un paso brusco de `'En reposo'` a `'Alta actividad'` o una permanencia mayor a 60 segundos dentro de la `'Sala de servidores'` ($40 \le X \le 60$, $40 \le Y \le 60$)[15].

<img width="1917" height="1140" alt="4 ejec" src="https://github.com/user-attachments/assets/361f7c2b-cacd-4243-bd60-9f02931baebd" />

#### 7.2. Análisis del flujo bidireccional con el Simulador y Filtros de Packet Tracer
Al pasar al modo **Simulation** activando los filtros **TCP**, **IoT TCP** e **IPsec**, verificamos por qué el flujo de red es bidireccional en ambos tramos de la topología:

* **Tramo 1 (PC4 Bogotá ↔ Tracker Relay en DMZ - Puerto TCP 5000):** Como la comunicación usa sockets **TCP**, primero se realiza el saludo de tres vías (*SYN*, *SYN+ACK*, *ACK*) entre `PC4` (`2001:1200:EA15:52::/64`) y el `Tracker_Server` (`2001:1200:EC15:1::12:5000`) pasando por `R1_BOG`. Cada segundo, cuando `PC4` envía un paquete con las coordenadas del empleado hacia la DMZ, el `Tracker_Server` responde en sentido inverso enviando un segmento **TCP ACK** de regreso hacia `PC4` para confirmar la recepción sin errores [15].

* **Tramo 2 (Tracker Relay en DMZ ↔ Tracker Dashboard en PC7 Madrid - Puerto TCP 6000):** Dado que `PC7` obtiene su IP por SLAAC, es `PC7` quien abre la conexión TCP saliente hacia `2001:1200:EC15:1::12:6000`. Cuando el `Tracker_Server` le reenvía cada lectura hacia la subred `2001:1200:EB25:52::/64`, el paquete llega a `R1_BOG`, el cual consulta su tabla de enrutamiento **EIGRPv6 (AS 55)** y lo dirige hacia la interfaz `Tunnel0` [15].

<img width="486" height="569" alt="Screenshot 2026-11-09 175454" src="https://github.com/user-attachments/assets/b45a99cd-df0b-4afb-bfd0-8714c2805be2" />

* **Doble encapsulación en la WAN (Túnel IPv6ip + VPN IPsec) y confirmación inversa:** Al entrar a `Tunnel0` en `R1_BOG`, el paquete IPv6 original se encapsula dentro de un paquete IPv4 con IP origen `86.106.81.1` e IP destino `86.106.81.26` (protocolo `0x29`), como se observa en la inspección de PDU en `ISP_NET`. Justo antes de salir por la interfaz serial `s0/3/0`, la ACL 110 activa el mapa criptográfico `VPN-MAP` y **IPsec** cifra todo el paquete agregando el encabezado **ESP Header** (protocolo `0x32`, con cifrado AES-256 y autenticación SHA), como se evidencia en la captura sobre `ISP_ESP` [8]. Al llegar a `R2_ESP` en Madrid, el router desencripta la capa ESP, retira el encabezado IPv4 del túnel y entrega el paquete IPv6 al `Multilayer Switch` hasta llegar a `PC7`. Finalmente, la pila de red de `PC7` envía de vuelta su paquete **TCP ACK** hacia `2001:1200:EC15:1::12:6000`, el cual viaja en sentido contrario (Madrid → Túnel IPsec en la WAN → R1_BOG → DMZ), completando el ciclo bidireccional [8,15].

<img width="557" height="585" alt="Screenshot 2026-11-09 182307" src="https://github.com/user-attachments/assets/ecea1066-876a-431c-82e7-8ea93f1b9312" />

<img width="486" height="545" alt="Screenshot 2026-11-09 182313" src="https://github.com/user-attachments/assets/7d69203a-3497-4b67-b910-5b00868f7b96" />
