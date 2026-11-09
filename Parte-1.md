## Esquema de direccionamiento y Diseño estructurado

***

### 1.1. Resumen

El proyecto final de Redes y Comunicación de datos implementará el diseño de una red empresarial de forma intercontinental, la cual va a conectar la sede en Bogotá con la sede en Madrid usando el apartado de transporte público, Internet WAN. 

Se trabajará con distintos conceptos desarrollados en todo el semestre, donde el diseño del laboratorio final reunirá varios protocolos de red. El principal reto consiste en que la red de transporte pública usa el protocolo IPv4 y las infraestructuras empresariales (Intranet Bogotá, Intranet Madrid y zona desmilitarizada) usan IPv6. Por lo que para poder obtener conectividad, se deberá tener en cuenta técnicas y conceptos de encapsulación, segmentación lógica, seguridad y distintos servicios esenciales de red.

***

### 1.2. Asignación de espacios de red

Como se menciona en el documento del proyecto final, se deberá establecer bloques de direccionamiento teniendo en cuenta el numero del grupo asignado en el laboratorio #2. En nuestro caso, el grupo es el numero 5 por lo que trabajaremos con X=5. Con esto, se obtiene lo siguiente:

* Internet WAN: 86.106.81.0/24
* Intranet Bogotá: 2001:1200:EA15::/48
* DMZ y enlace ISP_BOG: 2001:1200:EC15::/48
* Intranet Madrid: 2001:1200:EB25::/48
* Enlace IPS_ESP: 2001:1200:ED25::/48

***

### 1.3. Preguntas guía del diseño y decisiones de configuración

#### Asignación de direcciones IPv6 e IPv4

Para los computadores e impresoras de Bogotá y Madrid elegimos SLAAC junto con DHCPv6 sin estado (Stateless DHCPv6). Como en nuestra red las ACLs y los permisos de SNMP filtran por subred (/64 o /48) y no por host individual, no era necesario que un servidor llevara el registro de cada IP asignada.

Con este método, cada PC arma su propia dirección IPv6 Global Unicast tomando el prefijo /64 que anuncia su gateway (R1_BOG o el Multilayer Switch) y, gracias a la bandera ipv6 nd other-config-flag, consulta el pool DHCPv6 local únicamente para recibir la IP del servidor DNS y el dominio. En cambio, en los servidores de la DMZ y en los enlaces de los routers usamos direcciones estáticas para que las rutas, los túneles y los servicios nunca cambien de dirección.

#### Filtros de paquetes, página web y dominio DNS

Para cumplir con las restricciones de acceso al servidor web y de gestión SNMP, configuramos listas de control de acceso (ACLs) IPv6 extendidas [10]. Las ubicamos en la entrada (in) de las puertas de enlace de cada LAN (en las subinterfaces de R1_BOG y en las interfaces VLAN del Multilayer Switch), porque la buena práctica es bloquear el tráfico no deseado lo más cerca posible del origen antes de que consuma ancho de banda en el túnel WAN [9].

Además, personalizamos el archivo index.html en el servidor web de la DMZ con el mensaje de nuestro grupo (Equipo 5) y configuramos el servidor DNS con un registro tipo AAAA (usado para direcciones IPv6 de 128 bits), asociando el dominio de nuestras iniciales jebmlfbpjdor.net a la IP 2001:1200:EC15:1::10.

#### VLANs, enlaces troncales y protocolos de enrutamiento

Para separar el tráfico de invitados, empleados y servidores en los switches de capa 2, creamos las VLANs 51, 52 y 53, y configuramos los enlaces entre switches y hacia los routers como Trunks IEEE 802.1Q, cambiando la VLAN nativa a la 59 por seguridad [7]. En Bogotá resolvimos el enrutamiento inter-VLAN con el método Router-on-a-Stick en la interfaz fa0/1 de R1_BOG, mientras que en Madrid aprovechamos el Multilayer Switch 3650 creando interfaces virtuales SVI para que conmute entre VLANs directamente en capa 3.

En la nube de Internet (IPv4) dividimos el enrutamiento según la topología: configuramos EIGRP 5 en la ruta superior (pasando por ISP_NET) y OSPFv2 proceso 1 (área 0) en la ruta inferior (pasando por ISP_FL)[3,4,5,6]. En los routers de frontera ISP_BOG e ISP_ESP aplicamos redistribución mutua entre OSPF y EIGRP para tener redundancia si se cae un enlace, y pusimos como pasivas las interfaces que miran hacia la empresa [1,2]. Finalmente, para comunicar las redes IPv6 de Bogotá, la DMZ y Madrid, habilitamos EIGRPv6 (sistema autónomo 55) entre R1_BOG, R2_ESP y el switch multicapa.

#### Migración IPv6 sobre IPv4 y seguridad con VPN IPsec

Como las sedes de Bogotá y Madrid trabajan en IPv6 pero el proveedor de Internet en el medio solo enruta IPv4, implementamos un túnel manual IPv6 sobre IPv4 (tunnel mode ipv6ip) mediante la interfaz Tunnel0 entre R1_BOG y R2_ESP. Así, los paquetes IPv6 se encapsulan dentro de paquetes IPv4 para cruzar la WAN pública.

Para que esos paquetes no viajen en texto claro por Internet, configuramos una VPN IPsec sitio a sitio sobre las interfaces seriales s0/3/0 de R1_BOG y R2_ESP [8]. En la Fase 1 (ISAKMP) definimos cifrado AES de 256 bits, hash SHA, clave precompartida (vpnEquipo5) y Diffie-Hellman grupo 5; en la Fase 2 usamos un transform-set con ESP (esp-aes y esp-sha-hmac) asociado a una ACL que intercepta y cifra todo el tráfico entre las IPs públicas 86.106.81.1 y 86.106.81.26 [8].

#### Gestión con SNMP y servicio adicional implementado

Habilitamos el servicio SNMP con comunidades de lectura (RO) y escritura (RW) en cada sede y usamos las mismas ACLs extendidas en las interfaces de entrada para denegar el puerto UDP 161 a las VLANs de invitados y servidores, permitiendo que únicamente la VLAN 52 (Internal) gestione los equipos de su propia sede.

Como ajuste adicional en el servicio de localización (Employee Tracker), diseñamos el Tracker Relay en la DMZ para que escuche en dos puertos TCP independientes al mismo tiempo (puerto 5000 para la App de Bogotá y puerto 6000 para el Dashboard de Madrid)[11,12,13]. Hicimos esto porque PC7 en Madrid recibe su IP por SLAAC y no tiene una dirección fija a la cual el servidor pueda iniciarle la conexión; al abrir el puerto 6000 en el Relay, PC7 se conecta como cliente TCP saliente hacia la IP fija de la DMZ y recibe los datos en tiempo real sin fallos.

***

### 1.4. Desarrollo del esquema de direccionamiento y tablas de subredes

Como somos el Equipo 5, reemplazamos $X = 5$ en el bloque de Internet $86.106.76+X.0/24$, lo que nos dio el espacio base 86.106.81.0/24. Al revisar la topología WAN vimos que hay 7 enlaces seriales punto a punto entre los routers; como cada enlace serial solo necesita 2 direcciones IP útiles (una en cada extremo), aplicamos subneteo con máscara /30 (255.255.255.252), que avanza en saltos de 4 direcciones y nos entrega exactamente 2 IPs válidas por subred sin desperdiciar espacio. 

#### Tabla de subneteo IPv4 para enlaces WAN
Subred | Enlace Serial | Red /30 | IPs Útiles | Broadcast
* 1 | R1_BOG a ISP_BOG | 86.106.81.0/30 | .1 a .2 | 86.106.81.3
* 2 | ISP_BOG a ISP_NET | 86.106.81.4/30 | .5 a .6 | 86.106.81.7
* 3 | ISP_BOG a ISP_FL | 86.106.81.8/30 | .9 a .10 | 86.106.81.11
* 4 | ISP_NET a ISP_FL | 86.106.81.12/30 | .13 a .14 | 86.106.81.15
* 5 | ISP_NET a ISP_ESP | 86.106.81.16/30 | .17 a .18 | 86.106.81.19
* 6 | ISP_FL a ISP_ESP | 86.106.81.20/30 | .21 a .22 | 86.106.81.23
* 7 | ISP_ESP a R2_ESP | 86.106.81.24/30 | .25 a .26

En la tabla anterior se muestran las 7 subredes /30 consecutivas que sacamos del bloque 86.106.81.0/24 junto con su rango de direcciones utilizables y dirección de broadcast.

Para IPv6, reemplazamos $X = 5$ en los bloques /48 entregados en el mapa de la topología (2001:1200:EA15::/48 para Bogotá, 2001:1200:EC15::/48 para la DMZ y el túnel, 2001:1200:EB25::/48 para Madrid y 2001:1200:ED25::/48 para el enlace entre R2_ESP y el switch multicapa). Para crear las subredes pasamos del prefijo /48 al prefijo estándar /64 requerido por SLAAC, usando el cuarto bloque hexadecimal para poner el mismo número de la VLAN (51, 52 y 53) y así identificar de inmediato de qué red viene cada paquete al revisar las tablas de enrutamiento y las ACLs. 

#### Tabla de subredes IPv6 corporativas
Sede o Zona | Prefijo Base /48 | Subred /64 | Uso o VLAN | Gateway
* Bogotá | 2001:1200:EA15::/48 | 2001:1200:EA15:51::/64 | VLAN 51 Guest | ::1 (FE80::1)
* Bogotá | 2001:1200:EA15::/48 | 2001:1200:EA15:52::/64 | VLAN 52 Internal | ::1 (FE80::1)
* Bogotá | 2001:1200:EA15::/48 | 2001:1200:EA15:53::/64 | VLAN 53 Server/Print | ::1 (FE80::1)
* DMZ | 2001:1200:EC15::/48 | 2001:1200:EC15:1::/64 | Servidores DMZ | ::1 (FE80::1)
* Túnel WAN | 2001:1200:EC15::/48 | 2001:1200:EC15:FF::/64 | Tunnel0 BOG-MAD | ::1 y ::2
* Enlace MAD | 2001:1200:ED25::/48 | 2001:1200:ED25:1::/64 | R2_ESP a MLSW | ::1 y ::2
* Madrid | 2001:1200:EB25::/48 | 2001:1200:EB25:51::/64 | VLAN 51 Guest | ::1 (FE80::1)
* Madrid | 2001:1200:EB25::/48 | 2001:1200:EB25:52::/64 | VLAN 52 Internal | ::1 (FE80::1)
* Madrid | 2001:1200:EB25::/48 | 2001:1200:EB25:53::/64 | VLAN 53 Server/Print | ::1 (FE80::1)

En las subredes de usuario configuramos además la dirección link-local FE80::1 en el router y en el switch multicapa para que todas las VLANs tengan una puerta de enlace corta y fácil de verificar.

#### Tabla general de direccionamiento de la red
Dispositivo | Interfaz | Dirección IP / Prefijo | Gateway | Conexión o Rol
* R1_BOG | s0/3/0 | 86.106.81.1/30 | 86.106.81.2 | DTE a ISP_BOG
* R1_BOG | fa0/0 | 2001:1200:EC15:1::1/64 | N/A | Gateway DMZ
* R1_BOG | fa0/1.51 | 2001:1200:EA15:51::1/64 | N/A | GW BOG VLAN 51
* R1_BOG | fa0/1.52 | 2001:1200:EA15:52::1/64 | N/A | GW BOG VLAN 52
* R1_BOG | fa0/1.53 | 2001:1200:EA15:53::1/64 | N/A | GW BOG VLAN 53
* R1_BOG | Tunnel0 | 2001:1200:EC15:FF::1/64 | N/A | Túnel a R2_ESP
* ISP_BOG | s0/1/0 | 86.106.81.2/30 | N/A | DCE a R1_BOG
* ISP_BOG | s0/3/0 | 86.106.81.5/30 | N/A | DCE a ISP_NET
* ISP_BOG | s0/3/1 | 86.106.81.9/30 | N/A | DCE a ISP_FL
* ISP_NET | s0/3/0 | 86.106.81.6/30 | N/A | DTE a ISP_BOG
* ISP_NET | s0/2/0 | 86.106.81.13/30 | N/A | DCE a ISP_FL
* ISP_NET | s0/3/1 | 86.106.81.17/30 | N/A | DCE a ISP_ESP
* ISP_FL | s0/3/1 | 86.106.81.10/30 | N/A | DTE a ISP_BOG
* ISP_FL | s0/1/0 | 86.106.81.14/30 | N/A | DTE a ISP_NET
* ISP_FL | s0/3/0 | 86.106.81.21/30 | N/A | DCE a ISP_ESP
* ISP_ESP | s0/3/1 | 86.106.81.18/30 | N/A | DTE a ISP_NET
* ISP_ESP | s0/3/0 | 86.106.81.22/30 | N/A | DTE a ISP_FL
* ISP_ESP | s0/1/0 | 86.106.81.25/30 | N/A | DCE a R2_ESP
* R2_ESP | s0/3/0 | 86.106.81.26/30 | 86.106.81.25 | DTE a ISP_ESP
* R2_ESP | fa0/0 | 2001:1200:ED25:1::1/64 | N/A | Enlace a MLSW
* R2_ESP | Tunnel0 | 2001:1200:EC15:FF::2/64 | N/A | Túnel a R1_BOG
* MLSW 3650 | gi1/0/1 | 2001:1200:ED25:1::2/64 | N/A | Enlace a R2_ESP
* MLSW 3650 | Vlan51 | 2001:1200:EB25:51::1/64 | N/A | GW MAD VLAN 51
* MLSW 3650 | Vlan52 | 2001:1200:EB25:52::1/64 | N/A | GW MAD VLAN 52
* MLSW 3650 | Vlan53 | 2001:1200:EB25:53::1/64 | N/A | GW MAD VLAN 53
* Web_Server | fa0 | 2001:1200:EC15:1::10/64 | FE80::1 | Servidor Web DMZ
* DNS_Server | fa0 | 2001:1200:EC15:1::11/64 | FE80::1 | Servidor DNS DMZ
* Tracker_Server | fa0 | 2001:1200:EC15:1::12/64 | FE80::1 | Tracker Relay DMZ
* PC1 y PC3 | fa0 | SLAAC (EA15:51::/64) | FE80::1 | BOG VLAN 51 Guest
* PC2 y PC4 | fa0 | SLAAC (EA15:52::/64) | FE80::1 | BOG VLAN 52 Int
* PC5 y PC8 | fa0 | SLAAC (EB25:51::/64) | FE80::1 | MAD VLAN 51 Guest
* PC6 y PC7 | fa0 | SLAAC (EB25:52::/64) | FE80::1 | MAD VLAN 52 Int

Todos los PCs e impresoras de Bogotá y Madrid reciben automáticamente el servidor DNS 2001:1200:EC15:1::11 y el dominio jebmlfbpjdor.net mediante el pool DHCPv6 sin estado.