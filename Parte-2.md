## Parte 2: Comandos y Configuración

Para la segunda parte nos concentraremos en la configuración para cada servicio de red, donde se especificará que se hace en cada una de estos y se mostrará el comando aplicado.

***

### 2.1. Configuración inicial y aplicar seguridad en los dispositivos

**A. Configuración para R1_BOG y R2_ESP:**

Acá se usa el modo privilegiado para poder asignar el nombre de host, deshabilitar la búsqueda de DNS con error tipográfico, configuramos la clave secreta encriptada para usar el acceso privilegiado, asignar clave de consola para evitar interrupciones y habilitar la contraseña en las líneas virtuales VTY. Adicionalmente, en estos Routers de frontera, se activa el enrutamiento IPv6.


<img width="629" height="447" alt="image" src="https://github.com/user-attachments/assets/5aa76354-709b-47ff-a002-24b217393540" />


Para los routers de internet (ISP_BOG, IPS_NET, ISP_FL, ISP_ESP) se aplica el mismo comando pero se cambia el hostname y no se habilita el enrutamiento IPv6, pues la nube de internet usa IPv4.


**B. Configuración para switches de capa 2 y switch multicapa:**

Se configuró desde el SW1 al SW5 para asegurar las contraseñas estándar, banner motd y proteger las lineas VTY desde la 0 hasta la 15.

<img width="427" height="338" alt="image" src="https://github.com/user-attachments/assets/212ebf18-ad60-48e9-9b47-2d8b645d4a4f" />

Para el switch multicapa (Multilayer_Switch)de capa 3, se hace configura la seguridad basica ya mencionada, se habilita el motor de conmutación y se activa el enrutamiento para IPv4 e IPv6. Así, este dispositivo pueda actuar como router y conmute entre VLANs sin usar un router externo.

<img width="425" height="388" alt="image" src="https://github.com/user-attachments/assets/e70bc789-99f9-413a-a2a4-b29f823ce76e" />


***


### 2.2 Enlaces WAN seriales

Configuraremos las interfaces seriales WIC-2T con sus direcciones IPv4. Para cada extremo DCE (Marca el ritmo con el que se comunican )se define la frecuencia para establecer la sincronización de la transmisión, y para cada extremo DTE se signa la IP y se enciende la interfaz:

**A. ISP_BOG, extremo DCE hacia WAL y R1_BOG:**

<img width="308" height="436" alt="image" src="https://github.com/user-attachments/assets/d85f63e5-976b-4e6e-9158-35a513ed6529" />

**B. ISP_ESP, extremo DCE hacia R2_ESP:**

<img width="331" height="393" alt="image" src="https://github.com/user-attachments/assets/27405a0e-d74d-46ed-8269-f657702a3e19" />

**C. ISP_NET:**

<img width="297" height="393" alt="image" src="https://github.com/user-attachments/assets/19552505-e5b0-4231-95e4-aed0079d0563" />

**D. ISP_FL:**

<img width="335" height="329" alt="image" src="https://github.com/user-attachments/assets/fafd7b9d-d56b-4c0a-8622-b2f6f9f929a1" />

**E. Router corporativo hacia Internet (DTE):**

* **En R1_BOG:**

<img width="321" height="175" alt="image" src="https://github.com/user-attachments/assets/a8b5af75-87a9-4720-9799-fffde5b9f446" />

* **En R2_ESP:**
<img width="303" height="167" alt="image" src="https://github.com/user-attachments/assets/d37ad704-6351-4bff-b048-fd55944e9e8e" />


***


### 2.3. Enrutamiento en internet

Para este caso tenemos que asignarle EIGRP para las conexiones del ISP_NET menos para la ISP_FL, ya que esa como tiene OSPFv2 lo configuramos con esa salida para que no haya bucles de protocolos y pase de uno a otro. La red WAN se divide en dos dominios de enrutamiento, donde la parte de arriba trabaja con EIGRP [1][2] y el de abajo con OSPFv2 [3]. Luego, para los routers de frontera, es decir, ISP_BOG e ISP_ESP, se aplicará una redistribución bidireccional. OSPF se aplica en EIGRP con metricas manuales, y EIGRP se aplica en OSPF conservando subredes. Adicionalmente, las interfaces que van a los routers de la empresa se declaran como pasivas en EIGRP para que no se envien paquetes de enrutamiento innecesarios hacia los clientes. Es por ello que en los routers R1_BOG y R2_ESP se configura una ruta por defecto hacia la nube.[4][5][6]

A continuación se muestran los comandos de enrutamiento:

**A. ISP_NET:**

Se usa enrutamiento dual sin redistribución en ese nodo

<img width="265" height="249" alt="image" src="https://github.com/user-attachments/assets/74893f9c-8daa-4ab7-b6de-bf478bd96a72" />

**B. ISP_ FL:**

Se usa OSPF en el Backbone área 0

<img width="606" height="197" alt="image" src="https://github.com/user-attachments/assets/1f647478-2bdb-49cf-ab65-de6b04dcf152" />

**C. ISP_BOG (Router frontera):**

Se usa EIGRP, OSPF y redistribución

<img width="335" height="298" alt="image" src="https://github.com/user-attachments/assets/07758947-383f-49a7-a94b-caffa4ee8f11" />

**D. ISP_ESP (Router frontera):**

Se usa EIGRP, OSPF y redistribución

<img width="346" height="304" alt="image" src="https://github.com/user-attachments/assets/76bc9468-9bf3-432d-9f68-bef7e0f49206" />

**E. Rutas por defecto en routers corporativos:**

Esto lo hacemos para que el router de Bogotá sepa hacia dónde tiene que ir o cómo llegar a los diferentes destinos pasando en este caso por el ISP_BOG.

* En R1_BOG:

<img width="251" height="85" alt="image" src="https://github.com/user-attachments/assets/75291357-7995-49d3-bc26-594287722578" />

* En R2_ESP: 

<img width="264" height="85" alt="image" src="https://github.com/user-attachments/assets/8d6b6fa7-d348-493f-ac9c-d4b8c8f342bc" />


**Enlace “Trunks”, IEEE 802.1q. ¿En qué interfaces se deben configurar OSPF o EIGRP (no RIP), OSPFv2 o EIGRPv6 (no RIPng), y redistribución entre protocolos?.**

RTA/: 

Enlaces Troncales (IEEE 802.1Q):

•	Enlaces inter-switch de Capa 2: Entre SW1 y SW2/SW3 en Bogotá; entre Multilayer Switch y SW4/SW5 en Madrid. 

•	Enlace hacia el router en Bogotá: Interfaz fa0/1 de R1_BOG conectada a gi0/1 de SW1 

Enrutamiento IPv4 en Internet WAN (EIGRP y OSPFv2):

•	EIGRP (AS 5): En las interfaces seriales de ISP_BOG (s0/3/0), ISP_NET (s0/3/0 y s0/3/1) e ISP_ESP (s0/3/1). 

•	OSPFv2 (Área 0): En las interfaces seriales de ISP_FL (s0/3/1, s0/1/0, s0/3/0), ISP_BOG (s0/3/1), ISP_ESP (s0/3/0) e ISP_NET (s0/2/0).
 
Redistribución entre protocolos IPv4:

•	Exclusivamente en los routers de frontera del ISP: ISP_BOG e ISP_ESP, inyectando OSPF dentro de EIGRP (redistribute ospf 1 metric 1544 2000 255 1 1500) y EIGRP dentro de OSPF (redistribute eigrp 5 subnets). 

Enrutamiento IPv6 Corporativo (EIGRPv6):

•	Se configuró EIGRPv6 (AS 55) en la interfaz virtual del túnel (tunnel0) en R1_BOG y R2_ESP, en las subinterfaces y DMZ de R1_BOG, en la interfaz fa0/0 de R2_ESP y en las SVIs (vlan 51, 52, 53) y puerto enrutado gi1/0/1 del Multilayer Switch. 


***

### 2.4 Configuracion de capa 2: VLANs, enlaces troncales y puertos de acceso

Para esta parte se crea las 4 VLANs corporativas en cada uno de los conmutadores de acceso. Además, se configuran los enlaces trúncales siguiendo el estandar IEEE 802.1Q haciendo que el trafico de control de la VLAN nativa 59 viaje sin etiquetar y que sea aislado de la VLAN 1. Finalmente, se asignan los puertos de acceso hacia los PCs, servidores e impresoras [7]. A continuación se muestra el proceso de la configuración de lo ya antes mencionado: 

**A. Creación VLANS:**

<img width="253" height="317" alt="image" src="https://github.com/user-attachments/assets/f6835a22-114c-4c89-9178-c5ad4f349c64" />

**B. Configuración de enlaces truncales (Trunk):**

* En SW1 (Hacia SW2, SW3 y R1_BOG):

<img width="254" height="153" alt="image" src="https://github.com/user-attachments/assets/b594203a-7253-4cd9-93cb-879e9b6b1331" />

* En SW2 y SW3 (Hacia SW1 y entre ellos):

<img width="249" height="146" alt="image" src="https://github.com/user-attachments/assets/7eb6465e-4f1c-4c3d-a6f2-45aaaa46b01e" />

* En SW4 y SW5 (Madrid):

<img width="248" height="143" alt="image" src="https://github.com/user-attachments/assets/77b0098b-bbad-43b9-87db-6027a6889d68" />

* En Multilayer Switch (Enlaces de distribución hacia SW4 y SW5):

<img width="229" height="127" alt="image" src="https://github.com/user-attachments/assets/70d348b0-463f-4ca1-81b4-4bfde8dfebec" />

**C. Configuración de Puertos de Acceso:**

* En SW2:

<img width="271" height="365" alt="image" src="https://github.com/user-attachments/assets/c900245b-6540-468c-a13b-f09fc716b35a" />

* En SW3:

<img width="205" height="335" alt="image" src="https://github.com/user-attachments/assets/b24f4b9d-e209-4645-b3f2-eaa867517925" />

* En SW4:

<img width="259" height="365" alt="image" src="https://github.com/user-attachments/assets/a47a490c-9973-447e-9a67-3b7d077826a7" />

* En SW5:

<img width="250" height="355" alt="image" src="https://github.com/user-attachments/assets/2d92afa9-241f-4055-954c-10d9a7bc0664" />


***


### 2.5 Enrutamiento Inter-VLAN y Puertas de Enlace IPv6

En el router en Bogotá, se implementa router-on-a-stick sobre fa0/1 para levantar subinterfaces lógicas para cada VLAN asignando la IP de gateway (/64) con la dirección link-local FE80::1. Por otro lado, En Madrid el enrutamiento inter-VLAN se hace con el Multilayer switch usando interfaces virtuales de switch. El puerto gi1/0/1 de este switch se convierten un puerto enrutado de capa 3 para poder interconectarse con R2_ESP usando la subred 2001:1200:ED25:1::/64. A continuación se muestran los comandos de Gateway Inter-VLAN:

* En R1_BOG:

Se implementa router-on-a-stick con DMZ


<img width="355" height="683" alt="image" src="https://github.com/user-attachments/assets/6d39a732-35ab-4c8f-b9a9-05db853f838d" />

* Multilayer switch
<img width="338" height="604" alt="image" src="https://github.com/user-attachments/assets/b312eb64-df52-4b57-add9-3dc64d4204fb" />

* En R2_ESP (interfaz hacia multilayer switch)
<img width="374" height="186" alt="image" src="https://github.com/user-attachments/assets/b78c3953-1386-4a78-8076-88ecf0bfaa25" />


***

### 2.6. Servicios de Red: Asignación IPv6, DNS y Servidor Web

Se asignará IPv6 usando SLAAC y stateless DHCPv6 usando un esquema sin estado para evitar la sobrecarga de estado en tablas. El router y el MLSW envían mensajes RA , haciendo que las PCs autogeneren su dirección GUA con SLAAC y a consultar el servidor DHCP local para obtener el servidor DNS y el nombre del dominio (2001:1200:EC15:1::11 y jebmlfbpjdor.net). Adicionalmente activamos el servicio DNS y creamos un registro AAAA para asociar el dominio solicitado con la IP del servidor web.

Entonces, en resumen ¿por qué elegimos sin estado?:

1. Es suficiente: las ACLs y SNMP sólo necesitan saber en qué red está cada PC, no
su dirección exacta.
2. Cada PC queda en la red correcta de forma automática, porque el prefijo lo anuncia
su propio gateway.
3. Es más simple y eficiente: el servidor no guarda una tabla de direcciones, solo
entrega el DNS y el dominio.

A continuación se muestran los comandos de Asignación IPv6:

* R1_BOG:

<img width="596" height="471" alt="image" src="https://github.com/user-attachments/assets/11a1be00-de83-4d77-b677-d71702eb47a9" />
<img width="268" height="297" alt="image" src="https://github.com/user-attachments/assets/22f7fcdc-2eb5-4803-bf13-1e50c9c2641a" />

Acá podemos observar cómo si está entregando los valores completos de DNS y no solo generando la dirección con SLAAC.

* Multilayer Switch:

<img width="603" height="471" alt="image" src="https://github.com/user-attachments/assets/f46cbcd8-fc47-4f52-b60e-62189e06ea0c" />
<img width="245" height="296" alt="image" src="https://github.com/user-attachments/assets/07ee3240-1f9d-49a3-9bab-6e76ae867d9d" />

De misma manera los dispositivos de la red de madrid reciben su dirección y la información
DNS

**¿Qué método(s) de asignación se debe(n) configurar? ¿En qué terminales se deben configurar los servicios requeridos?**

RTA/:

Se configuró el mecanismo híbrido SLAAC y DHCPv6 stateless.Esto permite que los hosts configuren automáticamente su dirección IP global (GUA) y su puerta de enlace predeterminada mediante SLAAC, mientras consultan el servidor DHCPv6 para obtener parámetros adicionales que SLAAC no entrega (servidor DNS y nombre de dominio). Se descartó DHCPv6 con estado (Stateful) debido a limitaciones operativas del simulador Cisco Packet Tracer.

Los terminales donde se configuraron fueron:

* Servidores del servicio DHCPv6 -> En R1_BOG (fa0/1.51 y fa0/1.52) y en el Multilayer Switch (interfaces virtuales SVI vlan 51 y vlan 52 para Madrid).

**¿Cómo se gestiona el nombre de dominio personalizado y qué formato debe tener?**

RTA/:

mediante el servicio DNS alojado en DNS_Server (2001:1200:EC15:1::11). Se debe crear un registro de recurso tipo AAAA Record que vincule el nombre de dominio con la dirección IPv6 del Servidor Web (2001:1200:EC15:1::10). Para nuestro caso en este proyecto final, el formato asignado correspondió a: jebmlfbpjdor.net

***

### 2.7. Migración IPv6 sobre IPv4 y Enrutamiento Corporativo

Para que la red corporativa (IPv6) se pueda comunicar con la red de Internet (IPv4), levantamos una interfaz virtual tunnel0 en R1_BOG y R2_ESP con modo de transporte IPv6ip. Con este túnel activamos el protocolo de enrutamiento dinámico EIGRPv6, declarando pasivas las interfaces de acceso a usuarios para que no se sature los switches con distintos paquetes de enrutamiento. A continuación se muestra los comandos de configuración para cada dispositivo:

* En R1_BOG (Túnel 0 y EIGRPv6):

<img width="422" height="335" alt="image" src="https://github.com/user-attachments/assets/8e83f1a6-d228-49a2-b0d4-e9e62b7dfd11" />
<img width="345" height="378" alt="image" src="https://github.com/user-attachments/assets/c29fec19-cfd8-414f-90c8-135461d6e1a6" />

* En R2_ESP (Túnel 0 y EIGRPv6):

<img width="395" height="268" alt="image" src="https://github.com/user-attachments/assets/47aaee84-e0bd-4b37-bb1d-6ebc8137eec7" />
<img width="428" height="231" alt="image" src="https://github.com/user-attachments/assets/2a83e665-29b7-4c45-836d-1cc29d5f0bfb" />

* En Multilayer Switch (EIGRPv6 en Madrid):

<img width="256" height="272" alt="image" src="https://github.com/user-attachments/assets/34899400-3ca9-4a8f-a9ec-fa2c817b0c05" />
<img width="308" height="253" alt="image" src="https://github.com/user-attachments/assets/f3c87638-c08c-482b-9f3d-e85df396c040" />


Con las configuraciones anteriores, ahora podemos evidenciar que el flujo de mensajes pasa correctamente al otro lado de la topología:

<img width="591" height="591" alt="image" src="https://github.com/user-attachments/assets/64db8eff-c621-4b0d-9d10-c145b5fd5640" />

**¿Qué servicio(s) de migración se debe(n) implementar para permitir el acceso al servidor Web instalado en el DMZ configurado completamente en IPv6 a través de INTERNET en IPv4?**

RTA/:

Se implementa Túnel Manual IPv6 sobre IPv4, configurando el modo de encapsulación tunnel mode ipv6ip. Este mecanismo toma el paquete original IPv6 y le antepone una cabecera IPv4 pública, permitiendo que el tráfico IPv6 atraviese la nube WAN de Internet sin requerir que los enrutadores intermedios del proveedor entiendan o enruten IPv6.

***

### 2.8. Seguridad de la Información

Para que podamos proteger la información que pasa por la WAN pública, construimos un tunel IPsec (proceso de seguridad para que la
información no viaje tal cuál por lo mismo que vimos en encriptación que hay que esconder los mensajes para evitar vulnerabilidades [8]) entre RI_BOG y R2_ESP. Primero definimos una política ISAKMP fase 1 (encriptación AES 256, hash SHA, autenticación pre-compartida con clave vpnEquipo5 y Diffie-Hellman). Luego, definimos el transform-set ESP, vinculándolo con un crypto map activado sobre las interfaces físicas seriales de salida.

* R1_BOG:

<img width="437" height="157" alt="image" src="https://github.com/user-attachments/assets/79ddd6b8-f964-40df-957a-f6aadaa35837" />
<img width="423" height="308" alt="image" src="https://github.com/user-attachments/assets/dae88b04-3a96-4d34-bde7-f01e030d33c2" />

* R2_ESP:

<img width="440" height="228" alt="image" src="https://github.com/user-attachments/assets/a1166463-0744-4df2-9a18-9e3e224cb087" />
<img width="299" height="221" alt="image" src="https://github.com/user-attachments/assets/dad1854e-2107-47fa-9ad3-05174d5936ec" />

Ahora podemos evidenciar que si hacemos ping desde el PC7 al servidor web la información que viajaba se va encriptar.


***

### 2.9 Listas de Control de Acceso y Gestión SNMP

Implementamos ACLs IPv6 extendidas las cuales están ubicadas cerca al origen del trafico [9][10]. Además, en la VLAN 51 (guest) se deniega el puerto HTTPS (443) hacia el servidor web (2001:1200:EC15:1::10), haciendo que el trafico sea por HTTP (80). Finalmente, bloqueamos el puerto UDP 161 a todas las redes, dejando que los equipos de la VLAN 52 (internal) a enviar mensajes de monitoreo a sus enrutadores locales

* Multilayer switch:

<img width="623" height="282" alt="image" src="https://github.com/user-attachments/assets/b438c029-2753-4f2d-9078-bcc521964fbb" />
<img width="592" height="185" alt="image" src="https://github.com/user-attachments/assets/b18f8f42-2b45-4584-94a6-5a08ecda330a" />

* R2_MAD:

<img width="320" height="129" alt="image" src="https://github.com/user-attachments/assets/0713dd14-cf1c-4fc3-8743-4c287924aff5" />


En este caso el switch multilayer se encarga de hacer el filtro para gestionar la red del router
de madrid.

* R1_BOG:

<img width="609" height="382" alt="image" src="https://github.com/user-attachments/assets/2f5e6aee-eb89-439a-9d5e-76e52ac3e22d" />
<img width="573" height="295" alt="image" src="https://github.com/user-attachments/assets/51536fbe-8bd8-4b16-94b9-c2523fb303c0" />
<img width="340" height="237" alt="image" src="https://github.com/user-attachments/assets/a4ea00b2-7976-4e23-8e75-d42430b6ed86" />

**El Departamento de Tecnología le solicitó los siguientes filtros de paquetes: Todos los usuarios de laIntranet Bogotá acceden a la página web alojada en el servidor Web a través del protocolo HTTPs (puerto 443) y no por HTTP (puerto 80), exceptuando los usuarios invitados, que acceden por el puerto 80. Los usuarios invitados que ingresen a la Intranet Madrid deben tener restringido el acceso a la página web por HTTPs (puerto 443) y acceder por HTTP (puerto 80). Finalmente, los usuarios de la empresa en la Intranet Madrid sólo deben acceder al servidor Web por el puerto 443. ¿Qué servicio de red se debe configurar?**

RTA/: 

Se configura el servicio Listas de control de acceso IPv6 con la activacion de los servicios HTTP (puerto TCP 80) y  HTTPS (puerto TCP 443) en el web_Server y resolución de nombres en el servidor DNS con regitros tipo AAAA.

Servicio a configurar: Se debe configurar el servicio de Listas de Control de Acceso IPv6 Extendidas (IPv6 Access Control Lists - ACLs) combinadas con la activación de los servicios HTTP (puerto TCP 80) y HTTPS (puerto TCP 443) en el Servidor Web (Web_Server) y resolución de nombres en el Servidor DNS mediante registros tipo AAAA.

**¿Donde se deben ubicar las ACLs?**

RTA/:

Se deben ubicar lo mas cerca posible al origen del trafico en sentido entrante. Asi, se evita trafico no deseado y que no consuma ancho de banda a lo largo de la red troncal


**¿Qué servicio debe configurar para denegar el uso de SNMP a las demás VLANs?**

RTA/:

Se debe configurar el servicio IPv6 ACLs mediante reglas que hagan coincidir y descarten el tráfico del protocolo de transporte UDP en el puerto 161 (SNMP)

***

### 2.10. Módulo IoT / Software: Employee Tracker

Diseñamos un sistema de localización en interiores y telemetría de los empleados basados en cuatro componentes conectados mediante bluetooth low energy (BLE) y conexiones TCP. Primero se usa un Beacon BLE (empleado), el cual simula el desplazamiento fisico de un empleado en una cuadricula 100x100 metros y además transmite las coordenadas (x,y) de forma periódica. Luego, el Tracker APP escucha el beacon con la interfaz bluetooth y lo transmite mediante un socket cliente TCP hacia el servidor ubicado en la DMZ. El tracker server es el intermediario con IP fija (2001:1200:EC15:1::12) el cual escucha usando dos puertos concurrentes: el puerto 5000 recibe flujos de las tracker apps y el 6000 despacha eventos a los paneles de monitoreo conectados. Finalmente, el tracker Dashboard es un cliente TCP que se conecta al relay en el puerto 6000, procesa las tramas que entran, evalua si el empleado entro a una zona restringida por mas de 60 segundos o si tuvo cambios de actividad, l luego emite las alertas en consola.

**A. Código del Beacon BLE (Dispositivo Empleado):**

Se ubica en la pestaña Programming en el Beacon. Aqui, generamos un identificador institucional (EMP-005), definimos unas coordenadas base (50, 50) y variamos la posicion cada segundo en pasos maximos de 5 o -5 metros teniendo en cuenta los limites del edificio. [11][12][13][14]
```python
from physical import *
from bluetooth import *
from time import *
import random

# Identificador del empleado y UUID del beacon (terminan en 5 por el equipo 5)
EMPLOYEE_ID = "EMP-005"
BEACON_UUID = "{00000000-0000-0000-0000-000000000005}"

def main():
    Bluetooth.init()
    Bluetooth.enableBroadcast(True)

    # Posicion inicial: centro del edificio (0 a 100 m)
    x = 50
    y = 50

    while True:
        # El empleado se mueve un poco cada segundo (maximo 5 m por eje)
        x = x + random.randint(-5, 5)
        y = y + random.randint(-5, 5)

        # No dejar que se salga del edificio
        x = max(0, min(100, x))
        y = max(0, min(100, y))

        # Mensaje: ID;X;Y
        data = EMPLOYEE_ID + ";" + str(x) + ";" + str(y)
        Bluetooth.broadcastBeacon(BEACON_UUID, data)
        print("Beacon emitido: " + data)

        delay(1000)   # cada 1 segundo, como pide el enunciado

if __name__ == "__main__":
    main()

```

**B. Código de la Tracker App (PC4 - Bogotá):**

Se ubica en la pestaña programming en el PC4. Aquí, se inicia el servicio bluetooth local para capturar tramas BLE. Se agrega de forma aleatoria un estado de actividad fisica (70% probable para mantener el estado, 30% de cambio a reposo, en movimiento o alta actividad) y luego envia el paquete al tracker relay (2001:1200:EC15:1::12:5000). En caso de caerse la conexión, se reintenta automáticamente cada 5 segundos.

```python
rom bluetooth import *
from tcp import *
from time import *
import random

PC4_SERVICE = "{00000000-0000-0000-0000-0000000000a5}"

# Tracker Relay: Tracker_Server en la DMZ
RELAY_IP = "2001:1200:EC15:1::12"
RELAY_PORT = 5000

ESTADOS = ["En reposo", "En movimiento", "Alta actividad"]

client = TCPClient()
estado_actual = "En reposo"

# Estado de actividad aleatorio. Con 70% de probabilidad se mantiene
# el estado anterior; con 30% cambia a uno al azar. Asi el
# comportamiento es mas realista y los cambios bruscos son eventos.
def elegir_estado():
    global estado_actual
    if random.random() < 0.3:
        estado_actual = random.choice(ESTADOS)
    return estado_actual

# Llega un mensaje del beacon por Bluetooth
def onBtReceive(srcMac, srcService, dstMac, dstService, data):
    paquete = data + ";" + elegir_estado()
    print("Beacon -> " + paquete)
    if client.connected():
        client.send(paquete + "\n")
        print("   enviado al Tracker Relay")
    else:
        print("   (sin conexion con el Tracker Relay)")

# Cambia el estado de la conexion TCP
def onTCPConnectionChange(tipo):
    print("Conexion TCP cambio de estado: " + str(tipo))

def main():
    Bluetooth.init()
    service = BluetoothService()
    service.start(PC4_SERVICE)
    service.onReceive(onBtReceive)
    client.onConnectionChange(onTCPConnectionChange)
    print("Tracker App iniciada")

    # Cada 5 segundos, si no hay conexion con el Relay, reintenta
    while True:
        if not client.connected():
            print("Conectando al Tracker Relay [" + RELAY_IP + "]:" + str(RELAY_PORT) + "...")
            client.connect(RELAY_IP, RELAY_PORT)
        sleep(5)

if __name__ == "__main__":
    main()


```

**C. Código del Tracker Relay (Tracker Server - DMZ)**

Acá implementamos dos instancias concurrentes de TCPServer. Se acumula en un bufer el flujo continuo de bytes para delimitar lineas terminadas en /n. Cuando la tracker App remite una linea valida, sel servidor la replica a todos los dashboards activos.

```python
`from tcp import *
from time import *

APP_PORT = 5000    # aqui se conecta la Tracker App (PC4)
DASH_PORT = 6000   # aqui se conectan los Dashboards (PC7)

app_clients = []   # conexiones activas de la Tracker App
dashboards = []    # conexiones activas de Dashboards

# Envia una linea a todos los Dashboards conectados
def reenviar(linea):
    for d in list(dashboards):
        if d.connected():
            d.send(linea + "\n")
        else:
            dashboards.remove(d)

# Se conecta una Tracker App
def onAppNewClient(client):
    print("Tracker App conectada desde " + str(client.remoteIP()))
    app_clients.append(client)
    buffer = [""]

    def onReceive(data):
        # TCP es un flujo: se acumula y se corta por cada salto de linea
        buffer[0] = buffer[0] + data
        while "\n" in buffer[0]:
            linea, buffer[0] = buffer[0].split("\n", 1)
            if linea != "":
                print("App -> Relay: " + linea + "  | reenviando a " + str(len(dashboards)) + " dashboard(s)")
                reenviar(linea)

    def onChange(tipo):
        print("Conexion con la App cambio de estado: " + str(tipo))

    client.onReceive(onReceive)
    client.onConnectionChange(onChange)

# Se conecta un Dashboard
def onDashNewClient(client):
    print("Dashboard conectado desde " + str(client.remoteIP()))
    dashboards.append(client)

    def onChange(tipo):
        print("Conexion con el Dashboard cambio de estado: " + str(tipo))

    client.onConnectionChange(onChange)

appServer = TCPServer()
dashServer = TCPServer()

def main():
    appServer.onNewClient(onAppNewClient)
    dashServer.onNewClient(onDashNewClient)
    appServer.listen(APP_PORT)
    dashServer.listen(DASH_PORT)
    print("Tracker Relay escuchando: App en el puerto " + str(APP_PORT) + ", Dashboards en el " + str(DASH_PORT))
    while True:
        sleep(3600)

if __name__ == "__main__":
    main()



```

**D. Código del Tracker Dashboard (PC7 - Madrid):**

Se ubica en la pestaña de programming en la PC7. En este se conecta el relay en el puerto 6000, se desglosa cada mensaje en (ID,x,y,estado) y evalua:
* Si el empleado pasa de en reposo a alta actividad de forma repentina.
* Monitorea la estancia en la zona "Sala de servidores" (coordenadas 40≤X≤60, 40≤Y≤60). Si permanece mas de 60 segs continuos, dispara una alerta de seguridad

```python

from tcp import *
from time import *

RELAY_IP = "2001:1200:EC15:1::12"
RELAY_PORT = 6000

# Zona restringida: "Sala de servidores", un cuadrado en el centro del edificio (metros)
ZONA_NOMBRE = "Sala de servidores"
ZONA_X_MIN, ZONA_X_MAX = 40, 60
ZONA_Y_MIN, ZONA_Y_MAX = 40, 60
LIMITE_SEGUNDOS = 60

client = TCPClient()
buffer = [""]

# Estado por empleado: ultimo estado de actividad, cuando entro a la zona y si ya hubo alerta
empleados = {}

def en_zona(x, y):
    return ZONA_X_MIN <= x <= ZONA_X_MAX and ZONA_Y_MIN <= y <= ZONA_Y_MAX

def procesar(linea):
    partes = linea.split(";")
    if len(partes) != 4:
        return
    emp_id = partes[0]
    x = int(partes[1])
    y = int(partes[2])
    estado = partes[3]
    ahora = uptime()

    if emp_id not in empleados:
        empleados[emp_id] = {"estado": estado, "entrada_zona": None, "alertado": False}
    info = empleados[emp_id]

    # Alerta 1: actividad física anormal (de reposo a alta actividad de golpe)
    if info["estado"] == "En reposo" and estado == "Alta actividad":
        print("*** ALERTA: " + emp_id + " paso de 'En reposo' a 'Alta actividad' de forma repentina ***")
    info["estado"] = estado

    # Alerta 2: mas de 60 segundos en la zona restringida
    if en_zona(x, y):
        if info["entrada_zona"] is None:
            info["entrada_zona"] = ahora
            info["alertado"] = False
        tiempo = int(ahora - info["entrada_zona"])
        zona_txt = "DENTRO de " + ZONA_NOMBRE + " (" + str(tiempo) + " s)"
        if tiempo > LIMITE_SEGUNDOS and not info["alertado"]:
            print("*** ALERTA: " + emp_id + " lleva mas de " + str(LIMITE_SEGUNDOS) + " s en " + ZONA_NOMBRE + " ***")
            info["alertado"] = True
    else:
        info["entrada_zona"] = None
        info["alertado"] = False
        zona_txt = "fuera de zonas restringidas"

    print(emp_id + " | X=" + str(x) + " m, Y=" + str(y) + " m | " + estado + " | " + zona_txt)

def onReceive(data):
    buffer[0] = buffer[0] + data
    while "\n" in buffer[0]:
        linea, buffer[0] = buffer[0].split("\n", 1)
        if linea != "":
            procesar(linea)

def onChange(tipo):
    print("Conexion con el Relay cambio de estado: " + str(tipo))

def main():
    client.onReceive(onReceive)
    client.onConnectionChange(onChange)
    print("Tracker Dashboard iniciado")
    while True:
        if not client.connected():
            print("Conectando al Tracker Relay [" + RELAY_IP + "]:" + str(RELAY_PORT) + "...")
            client.connect(RELAY_IP, RELAY_PORT)
        sleep(5)

if __name__ == "__main__":
    main()

```

***

### ## Uso de inteligencia artificial

### Modelos implementado: Claude Opus 5.5

> Mensaje: 

Qué soluciones podemos implementar en nuestra topología dado que estábamos viendo documentación e identificamos que dos routers conectados directamente no pueden tener protocolos de enrutamiento dinámico diferentes, en este caso nosotros tenemos ISP_FL con OSPFv2 conectado directamente al ISP_NET con EIGRP. 

> Respuesta: 

<img width="800" height="800" alt="image" src="https://github.com/user-attachments/assets/ba5910ae-5bf8-4fd8-bb1b-9c29f3c17f7c" />

> Recursos de donde saco la información y de donde confirmamos veracidad:

* https://indect.fei.tuke.sk/SmerovacieAlgoritmyVpocitacovychSietach/Prednasky/en_ROUTE_v7_Ch04_Manipulating_Routing_Updates.pdf
* https://www.scribd.com/presentation/659160637/En-Route-v7-Ch04
* https://www.networkstraining.com/?p=740
* https://community.cisco.com/t5/networking-knowledge-base/how-to-redistribute-routing-protocols/ta-p/3131169


***

> Mensaje: 

Estamos configurando el DHCPv6 y lo vamos a manejar con DHCP sin estado pero los dispositivos nunca logran obtener la información DNS, que soluciones se pueden implementar y por qué estamos teniendo este error? 

> Respuesta: 

<img width="800" height="800" alt="image" src="https://github.com/user-attachments/assets/176b9583-6033-4bd6-8c8d-62477b8b4351" />

> Links de verificación y de donde la inteligencia saco la información: 

* https://community.cisco.com/t5/ipv6/dhcpv6-assigns-the-same-ipv6-to-multiple-hosts/td-p/4929165
* https://community.cisco.com/t5/ipv6/dhcpv6-assigns-the-same-ipv6-to-multiple-hosts/m-p/4930714/highlight/true
* https://community.cisco.com/t5/discusiones-routing-y-switching/multilayer-switch-ipv6-with-vlans/m-p/5219515
* https://www.rfc-editor.org/rfc/rfc8415


***

> Mensaje: 

Cómo podemos ir implementando el código o que conceptos debemos de tener presentes para empezar con el desarrollo de las funcionalidades del Beacon y todo lo relacionado? Nos podrías ayudar con un código inicial para poder comprender. 

> Respuesta 

<img width="800" height="800" alt="image" src="https://github.com/user-attachments/assets/e02123fa-2706-4ce9-bdfc-e921a38ae171" />

<img width="800" height="800" alt="image" src="https://github.com/user-attachments/assets/532ed8df-0e89-4100-951d-17874b396724" />

<img width="800" height="800" alt="image" src="https://github.com/user-attachments/assets/8246af9a-cac4-4d39-bb7e-4a15ae7cd5c3" />

<img width="800" height="800" alt="image" src="https://github.com/user-attachments/assets/a062fac0-aad9-4f1f-8e5b-693dcbe10408" />


> Links de donde se valido la información y saco la información: 

* https://tutorials.ptnetacad.net/help/default/iot_python_api.htm
* https://docs.python.org/3/library/functions.html#dir


***


> Mensaje: 

Se puede aplicar ACLs sobre las conexiones seriales? o túnel? 

> Respuesta: 

En un router Cisco real

En principio, sí: una ACL IPv6 se aplica a una interfaz IPv6 con el comando ipv6 traffic-filter, y tanto la serial como el túnel son interfaces del router. Pero en esta topología, cada una tiene un problema distinto.

En la serial: por la serial no viaja el tráfico IPv6 de los usuarios “a la vista”. Viaja dentro del túnel (IPv6 encapsulado en IPv4, protocolo 41) y además cifrado con IPsec:

Una ACL IPv6 en la serial no ve nada, porque ahí solo hay paquetes IPv4.
Una ACL IPv4 solo ve el encabezado exterior (las direcciones de los extremos y el protocolo ESP). No puede ver los puertos (80, 443, 161) de los usuarios, porque van cifrados. Además, una ACL mal hecha en una interfaz con crypto map puede romper la VPN.

En el túnel: es el lugar correcto en teoría, porque ahí el tráfico ya está descifrado y desencapsulado, y se ven las direcciones y los puertos IPv6. Sería el punto natural para que cada router filtre lo que llega de la otra sede (filtrado en destino).

En Packet Tracer

El 2811 de Packet Tracer no permite aplicar ACLs en la interfaz de túnel. Al intentarlo:

R1_BOG(config)#interface tunnel0
R1_BOG(config-if)# ipv6 traffic-filter ACL_BLOQUEO_SNMP in
                        ^
% Invalid input detected at '^' marker.

Se puede comprobar con la ayuda del CLI: ipv6 ? dentro de interface tunnel0 no muestra la opción traffic-filter, mientras que dentro de una subinterfaz sí aparece.

La solución implementada: filtrar en el origen, de forma recíproca

En lugar de filtrar lo que llega por el túnel, cada sede filtra lo que sale de sus propias VLANs, con ACLs de entrada en los gateways (las subinterfaces de R1_BOG y las SVIs del MLSW). Esto coincide con la regla general de Cisco: ubicar las ACLs extendidas lo más cerca posible del origen del tráfico que se quiere filtrar.

La VLAN Internal de cada sede no puede enviar SNMP hacia ninguna dirección de los equipos de la otra sede, incluidas las direcciones del túnel.
Las VLANs Guest y Server/Printer bloquean todo el SNMP.
Las reglas de HTTP/HTTPS se aplican igual, en el origen.

El resultado: ningún tráfico prohibido llega a entrar al túnel, porque se descarta en la primera puerta.

La desventaja, reconocida como mejora futura: la protección de cada sede depende de que la otra esté bien configurada. En una red real se complementaría con filtrado en destino (en el túnel) y con SNMPv3 (defensa en profundidad).

> Links de verificación de la información: 

* https://www3-realm.cisco.com/en/US/docs/ios-xml/ios/ipv6/command/ipv6-i1.html
* https://netacad.fit.vutbr.cz/wp-content/uploads/ccna/ccna2/v50/lectures/CCNA2_Chapter9.pdf
* https://netacad.fit.vutbr.cz/wp-content/uploads/ccna/ccna4/ppt/CNv6_4_ACL.pdf


***

## ¿Cómo se realizó la validación de la información? 

Como bien pudimos observa después de cada mensaje le preguntábamos a la IA sobre las fuentes de donde saco la información, por lo que nosotros nos sentábamos a revisarla y hacíamos la respectiva prueba.