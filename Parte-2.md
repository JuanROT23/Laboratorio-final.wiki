## Parte 2: Comandos y Configuración

Para la segunda parte nos concentraremos en la configuración para cada servicio de red, donde se especificará que se hace en cada una de estos y se mostrará el comando aplicado.

***

### 2.1. Configuración inicial y aplicar seguridad en los dispositivos

**A. Configuración para R1_BOG y R2_ESP:**

Acá se usa el modo privilegiado para poder asignar el nombre de host, deshabilitar la búsqueda de DNS con error tipográfico, configuramos la clave secreta encriptada para usar el acceso privilegiado, asignar clave de consola para evitar interrupciones y habilitar la contraseña en las líneas virtuales VTY. Adicionalmente, en estos Routers de frontera, se activa el enrutamiento IPv6.


`enable //Modo privilegiado
configure terminal // Modo de configuración global
hostname R1_BOG – R1_ESP //Se le pone un nombre al equipo para tener la
referencia
no ip domain-lookup //Desactiva la resolución DNS. Así si alguien pone mal
el comando no lo va a buscar como DNS y no se va a bloquear
enable secret class //Definimos clave para el enable
banner motd # Acceso solo personal autorizado - Equipo 5 # //Mensaje
ipv6 unicast-routing //Activa el manejo de IPv6
line console 0 //Configurar la línea de consola
password cisco // Asigna contraseña cisco a la consola
login //Activa la verificación de la contraseña
logging synchronous //Evita que los mensajes del sistema interrumpan lo que se
escribe
exit
line vty 0 4 //Configura las líneas VTY
password cisco
login
exit
end
copy running-config startup-config //Guarda la configuración`

Para los routers de internet (ISP_BOG, IPS_NET, ISP_FL, ISP_ESP) se aplica el mismo comando pero se cambia el hostname y no se habilita el enrutamiento IPv6, pues la nube de internet usa IPv4