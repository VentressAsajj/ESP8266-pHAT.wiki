## Configuración pHAT
Hay que poner el modo monitor el ESP8266 para snifar, para ello debemos actualizar el firmware del bichito. 

Descargamos el software de:
              https://github.com/larsjuhljensen/phatsniffer

En el directorio esp8266 que si lo ejecutamos cargamos el firmware.
**cd esp8266/**
**./install.sh**

De pHAT hay muy poca documentación, así que he ido recopilando y poniendo la info que encuentro para que quede todo muy clarito :)

Una cosa muy importante es que a la hora de actualizar el firmware he perdido la comunicación serie con el ESP8266.

Un articulo encontrado por el mundo mundial decía que el ping de reincio del ESP8266 estaba conectado al GPIO 17 en la Raspberry y el GPIO #0 del ESP8266 era el GPIO 27 de la Raspebery. Esto permite poner en modo programación al ESP8266. Con la última versión de Raspbian, Jessie, tenemos un módulo en python, **gpiozero** que podemos usar para comunicarnos con el ESP.