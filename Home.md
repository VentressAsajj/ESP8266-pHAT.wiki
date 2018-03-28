# Configuración del ESP8266 pHAT de Pimoroni en RaspberryPi Zero

***
## Introducción
ESP8266 pHAT no tiene una librería de python para usarlo, es necesario usar un emulador de terminal como Minicom.
Cuando descargas el software hay que para los mensajes de la consola, para esto deberemos editar, aunque no hará falta puesto que lo hace el software de instalación, pero aún así verificar los siguientes parámetros en el fichero **/boot/cmdline.txt**
> dwc_otg.lpm_enable=0 console=tty1 root=/dev/... rootfstype=**TipoFS** elevator=deadline fsck.repair=yes rootwait quiet splash plymouth.ignore-serial-consoles
##  Descarga del software 
curl https://get.pimoroni.com/iotphat | bash
## Configuración ESP IoT pHAT
Se instala el paquete minicom si no está instalado. El ESP IoT viene preinstalado con el firmware AT básico para usarse, sin necesidad de instalar herramientas adiccionales, aunque más adelante se indicará cómo hacerlo.
**Nota: cada comando que se ejecuta debe tener la secuencia de Enter y Control J. CR + LF **

    # minicom -b 115200 -o -D /dev/ttyAMA0

## Referencias
https://learn.pimoroni.com/tutorial/hal13/getting-started-with-iot-phat
https://forums.pimoroni.com/t/wifi-sniffing-with-pi-zero-w-and-esp8266-phat/4476