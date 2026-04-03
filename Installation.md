# Instalación
Los ficheros proporcionados deben flashearse en la dirección de memoria apropiada. Si no
es la primera vez que flasheas y/o has usado ya arduino con la placa que vas a utilizar,
en principio solo te hace falta el de firmware. Ya que este proyecto usa las particiones
por defecto para el esp32-c3.

| Dirección | Fichero        |
|:---------:|:---------------|
|  0x00000  | bootloader.bin |
|  0x08000  | partitions.bin |
|  0x10000  | firmware.bin   |

## Modo carga de firmware
El esp32-c3 (y el s3) tiene la particularidad de que se puede poner en modo usb-cdc. Esto
es, la posibilidad de que simule un puerto serie a través del puerto usb sin necesidad de
tener un chip convertidor USB-TTL para comunicar con el PC. La desventaja que tiene esto
es que hasta que no arranca el microcontrolador no se activa y el pc no lo reconoce nada 
más enchufarlo al usb. La placa esp32-c3 supermini no tiene usb-ttl físico por lo que
se tiene que programar de este modo, lo mismo pasa con la versión del hackbadge_r2a pese
a usar una versión esp32-c3-wroom.

En general, para forzar a entrar en modo carga de firmware y poder flashear en cualquier
esp32 se suele hacer manteniendo el botón "BOOT" mientras se pulsa y suelta el de "RESET".

Estos dos botones los incluye la placa esp32-c3 supermini de la versión r1a (si montas 
una DIY recomiendo usar la supermini), pero en la versión r2a no están. Lo bueno es, que 
tanto para la versión *r1a* y la *r2a*, el **gpio 9** está asociado al botón izquierdo de la 
cruceta, y este es el que está vinculado a "boot".

> ℹ️ **TL;DR**: tanto para la r1a y la r2a para forzar a modo de carga de firmware: 
  **teniendo el hackbadge apagado mantener el botón de la izquierda mientras
  se conecta fisicamente el usb**, si no enciende la pantalla pero sí el led de encendido 
  es buena señal.

<center>

![Firmware upload force](img/hackbadge_boot_mode.svg "Forzar a carga de firmware")

</center>

Cuando se usa esptool o PlatformIO no suele ser necesario, pero a veces no lo reconoce.
Para el uso del navegador es imprescindible.

## Uso de esptool
De acuerdo a la tabla de arriba se puede flashear usando esptool desde la terminal con:
```bash
esptool --chip esp32c3 write_flash 0x0 bootloader.bin 0x8000 partitions.bin 0x10000 firmware.bin
```
Si no es la primera vez omitir `0x0 bootloader.bin` y `0x8000 partitions.bin`.

## Cargar binario desde el navegador
Sólo funciona en navegadores que implementen la [API Web Serial](https://developer.mozilla.org/en-US/docs/Web/API/Serial#browser_compatibility).

Se puede flashear usando alguna de las siguientes webs:
* https://esptool.spacehuhn.com/

![spacehuhn espwebtool](img/flash_espwebtool.png "Herramienta web para flashear esp de Spacehuhn")

* https://adafruit.github.io/Adafruit_WebSerial_ESPTool/

![Adafruit Webserial flasher](img/flash_adafruit_webserial.png "Web de Adafruit para flashear esp32")

Lo mismo que usando esptool, hay que cargar el fichero adecuado en cada dirección de
memoria si es la primera vez, sino solo el *firmware.bin*.

## Instalar desde código fuente
1. Instalar VSCode y dentro la extensión PlatformIO IDE.
2. Elegir el target debajo según la placa que tengas.
3. Pulsar sobre la flecha de Upload.

Si nunca has usado PlatformIO sólo necesitas saber que botones pulsar en la barra inferior
para subir el firmware. Asignando los siguientes números:

![PlatformIO buttons](img/platformio.png "Botones de platformio")

1. Botón para compilar el firmware sin cargarlo a la placa.
2. Subir el firmware a la placa (también compila previamente si ha habido cambios).
3. Limpiar el proyecto, elimina los compilados.
4. Conectarse por el puerto serie a la placa.
5. Aquí tienes que elegir tu dispositivo, si eliges mal no funcionará el código porque
   los pines asignados cambian en cada versión. Si la pantalla no hace nada es por eso.
6. Esto es el puerto serie del dispositivo, recomiendo dejarlo en Auto pero si tienes
   algún adaptador de usb a ttl conectado puede confundirse y te tocará elegir a mano.