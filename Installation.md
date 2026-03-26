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

## Uso de esptool
De acuerdo a la tabla de arriba se puede flashear usando esptool desde la terminal con:
```bash
esptool --chip esp32c3 write_flash 0x0 bootloader.bin 0x8000 partitions.bin 0x10000 firmware.bin
```
Si no es la primera vez omitir `0x0 bootloader.bin` y `0x8000 partitions.bin`.

## Cargar binario desde el navegador
Sólo funciona en navegadores que implementen la [API Web Serial](https://developer.mozilla.org/en-US/docs/Web/API/Serial#browser_compatibility).

**Importante**: si tu placa es la versión r2a es muy probable que no consigas que se
conecte a la placa por el puerto serie y tengas que usar esptool/PlatformIO para subir
el firmware. En la versión r1a (o diy) puedes forzar el modo carga de firmware. Esto se
hace pulsando el botón de reset mientras se mantiene el botón de boot presionado.

Se puede flashear usando alguna de las siguientes webs:
* https://adafruit.github.io/Adafruit_WebSerial_ESPTool/

![spacehuhn espwebtool](img/flash_espwebtool.png "Herramienta web para flashear esp de Spacehuhn")

* https://esptool.spacehuhn.com/

![Adafruit Webserial flasher](img/flash_adafruit_webserial.png "Web de Adafruit para flashear esp32")

Lo mismo que usando esptool, hay que cargar el fichero adecuado en cada dirección de
memoria si es la primera vez, sino solo el *firmware.bin*.

## Instalar desde código fuente
1. Instalar VSCode y dentro la extensión PlatformIO IDE.
2. Elegir el target debajo según la placa que tengas.
3. Pulsar sobre la flecha de Upload.

Al igual que en el método de navegador, puede que no conecte bien para subir el firmware,
especialmente la primera vez ya que le faltará configurar cosas como el usb-cdc.
* En el caso de los dispositivos que tengan la placa esp32-c3 supermini (r1a o diy) usar
  el método de reset+boot descrito arriba. 
* En el caso del r2a no tiene botones de reset y boot. La solución fácil es conectar el
  usb físico justo antes de que empiece a cargar el código y en alguna ocasión habrá 
  suerte. Si observas la terminal es justo en este punto:

![upload firmware moment](img/upload_firmware_moment.png "Momento de conectar USB al cargar firmware")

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