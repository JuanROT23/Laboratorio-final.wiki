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


1.3. 


***


1.4.