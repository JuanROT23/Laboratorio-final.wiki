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