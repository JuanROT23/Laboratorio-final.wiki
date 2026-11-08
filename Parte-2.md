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


### 2.2 Enlaces WAN seriales

Configuraremos las interfaces seriales WIC-2T con sus direcciones IPv4. Para cada extremo DCE se define la frecuencia para establecer la sincronización de la transmisión, y para cada extremo DTE se signa la IP y se enciende la interfaz:

A. ISP_BOG, extremo DCE:

`configure terminal
interface s0/1/0
 description Enlace a R1_BOG
 ip address 86.106.81.2 255.255.255.252
 clock rate 64000
 no shutdown
exit
interface s0/3/0
 description Enlace a ISP_NET
 ip address 86.106.81.5 255.255.255.252
 clock rate 64000
 no shutdown
exit
interface s0/3/1
 description Enlace a ISP_FL
 ip address 86.106.81.9 255.255.255.252
 clock rate 64000
 no shutdown
exit
end
copy running-config startup-config`