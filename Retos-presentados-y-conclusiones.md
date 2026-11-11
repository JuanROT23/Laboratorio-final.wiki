# Retos presentados: 

A lo largo de este ultimo laboratorio tuvimos varios retos en la implementación de diferentes funcionalidades que se solucionaron mediante análisis profundo e investigación de conceptos. 

Sin embargo esto no significa que se haya dejado por fuera ninguna funcionalidad o que se haya omitido por temas de compatibilidad. 

### DEHCPv6 en servidor: 

Para este primer reto identificamos que el servidor DHCP ubicado en la red de Bogotá no le terminaba de dar la información del DNS a nuestros dispositivos. Indagando un poco con ayuda de inteligencias artificiales y la web pudimos encontrar una limitación en la compatibilidad de la función relay en packet tracer. Esta básicamente en la encargada de recibir las solicitudes de los dispositivos que van dirigidos hacía un servidor DHCP y redirigirlos para que este último pueda darles la información relevante y completa a cada dispositivo final. Cómo dato adicional nosotros ya habíamos trabajado con el DHCP server dentro de la red con uso de direcciones IPv4, lo que nos guio un poco a buscar esa limitante, en este caso, temas de compatibilidad con IPv6. 

Lo que decidimos hacer en este caso fue implementarlo dentro del router R1 de Bogotá y simplemente configurar el servidor con fines académicos y no funcionales para este laboratorio. 

Por lo que como recomendación a próximos grupos que quieran emplear una práctica de laboratorio con sus conocimientos aprendidos en redes les recomendamos no buscar documentación directa de cisco, ya que en estos últimos no va a haber información de limitaciones sobre la implementación de ciertas funciones en la aplicación. En lo contrario les invitamos a buscar en foros en donde diferentes estudiantes o profesionales cuenten de su experiencia y así logren identificar una limitante para su laboratorio antes de tiempo. 

### Configuración de ACLs: 

En este caso nosotros nos enfrentamos a una limitante de configuración de ACLs en el túnel empleado para la migración. Nuestra idea principal era implementar los filtros de tráfico en este punto ya que consideramos importante a la hora de la seguridad en la gestión de redes de forma remota. Sin embargo identificamos que no se nos permitía asignar un ACL a la interfaz del túnel, dándonos directamente un mensaje de comando invalido. 

Para este segundo escenario lo que nosotros buscamos fue en base al problema anterior. No buscamos limitantes directamente documentadas por cisco, sino que buscamos foros en los que nos pudieran hablar de eso, aquí seria donde encontraríamos que esta funcionalidad no es compatible para cisco packet tracer. 

Como solución, logramos identificar una salida frente a la protección de gestión de redes de forma remota, ya que una persona con la información de las comunidades y la dirección puede acceder fácilmente a estas. Por lo que, decidimos bloquear todo el flujo de información por el puerto 161 (SNMP) que salga desde la red hacía las direcciones del router de Bogotá y viceversa.

Para esta solución identificamos que no es lo mejor en cuento a práctica ya que estamos dejando en manos de otra persona la gestión y seguridad de nuestra red, por lo que en la vida real esta solución no se debe aplicar de ninguna forma, solamente se implemento en este laboratorio por motivos académicos, sin embargo no refleja en su totalidad cómo se manejan las redes en la vida real. 

### SNMPs y Switch multicapa: 

Para este escenario habíamos realizado la configuración previa de los que son las ACLs en switch multicapa de nuestra red de España. Lo que paso a continuación es que a pesar de estas configuradas las comunidades de lectura y de escritura del SNMP, el switch recibía la petición pero no resolvía una respuesta. Por lo que, nuestra primera duda fue que había una limitación IPv6 en el agente SNMP y probamos con una dirección de prueba IPv4 e identificamos que de igual forma no se llegaba a desarrollar la solicitud dentro del switch.

Finalmente concluimos que lo mejor seria hacer uso del SNMP en el router que si desarrollaba la solicitud y dejar a cargo el switch multicapa sobre el tráfico de datos con sus respectivos ACLs y la protección de la red de Bogotá. 


# Conclusiones: 

Este laboratorio evidenció lo delicada que es la gestión de una red distribuida. Comúnmente se asume que el tráfico sobre Internet es privado, pero al tener que integrar sedes intercontinentales comprobamos la necesidad absoluta de proteger los datos en tránsito. La combinación del túnel IPv6 sobre IPv4 para lograr la conectividad, junto con la encriptación IPsec y las listas de control de acceso, demostró cómo se debe blindar una red empresarial contra posibles vulnerabilidades e interceptaciones.

El proyecto nos exigió ir más allá de la simple configuración de comandos. Al enfrentarnos a las limitaciones del simulador, fortalecimos nuestra capacidad para aislar errores capa por capa (verificando desde la conectividad ICMP hasta los puertos UDP/TCP), lo que nos permitió encontrar soluciones alternativas válidas y mantener el cumplimiento de todos los requerimientos técnicos.

Finalmente, la integración simultánea de enrutamiento dinámico (OSPF y EIGRP), segmentación lógica (VLANs), servicios de infraestructura (DHCPv6 y DNS), telemetría IoT y criptografía, nos brindó una perspectiva profunda de cómo se administra y asegura una arquitectura de red moderna en el mundo real.