RaspberryPi Zero con pHAT IoT ESP8266

### Introducción
ESP8266 pHAT no tiene una librería de python para usarlo, es necesario usar un emulador de terminal como Minicom.
Cuando descargas el software hay que para los mensajes de la consola, para esto deberemos editar, aunque no hará falta puesto que lo hace el software de instalación, pero aún así verificar los siguientes parámetros en el fichero **/boot/cmdline.txt**
> dwc_otg.lpm_enable=0 console=tty1 root=/dev/... rootfstype=**TipoFS** elevator=deadline fsck.repair=yes rootwait quiet splash plymouth.ignore-serial-consoles
