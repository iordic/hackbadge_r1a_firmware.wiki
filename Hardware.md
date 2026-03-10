# Hardware
Este firmware está pensado para el microcontrolador esp32-c3 con memoria de 4MB de flash.
Se puede adaptar facilmente a otros chips de esp32 si hiciera falta.

El proyecto ahora mismo está enfocado en la versión r1a del hackbadge pero ofrece la
opción de entorno de montar tu propia versión. Y en un futuro próximo se espera que pueda
estar funcionando en la versión r2a.

La versión r1a trae soldada una placa esp32-c3 supermini sobre la pcb principal.

## Versión R1A
![Hackbadge r1a](img/hackbadge_r1a.jpg "Hackbadge r1a")
El hardware de la versión r1a consta de:
- placa esp32-c3 supermini
- pantalla OLED de 1.3" con resolución de 128x64px y driver SSH1106.
- 4 neopíxeles rgb ws2812
- 5 botones de tipo push

No contiene el módulo cc1101 integrado pero está pensado para conectarle en la parte
trasera el típico módulo que lleva la inscripción v2.0:

![Pinout cc1101 v2.0](img/cc1101_v2_pinout.jpg "Pinout del módulo cc1101 v2.0")

Pines asignados:

| ESP32-C3 GPIO | Uso                | Protocolo | Módulo            |
|:-------------:|:-------------------|:---------:|:------------------|
|       0       | SCL                |    I2C    | Oled SSH1106 1.3" |
|       1       | SDA                |    I2C    | Oled SSH1106 1.3" |
|       2       | Neopíxel           |     -     | Neopíxel ws2812   |
|       3       | MISO               |    SPI    | CC1101 connector  |
|       4       | MOSI               |    SPI    | CC1101 connector  |
|       5       | Botón return/enter |     -     |                   |
|       6       | Botón abajo        |     -     | Cruceta           |
|       7       | Botón derecha      |     -     | Cruceta           |
|       8       | Botón arriba       |     -     | Cruceta           |
|       9       | Botón izquierda    |     -     | Cruceta           |
|      10       | SCLK               |    SPI    | CC1101 connector  |
|      20       | CS                 |    SPI    | CC1101 connector  |
|      21       | GDO0               |     -     | CC1101 connector  |
|      NC       | GDO2               |     -     |                   |


## Versión R2A
![Hackbadge r2a](img/hackbadge_r2a.jpg "Hackbadge r2a")

Tiene los mismos módulos que la versión r1a pero además añade un cc1101 ya integrado en
la pcb principal. Como contrapartida se pierde el conector trasero que podría usarse para
diferentes módulos si no quisiera usarse el cc1101.

La tabla de pines asignados en esta versión es:

| ESP32-C3 GPIO | Uso                | Protocolo | Módulo            |
|:-------------:|:-------------------|:---------:|:------------------|
|       1       | MISO               |    SPI    | CC1101            |
|       2       | Neopíxel           |     -     | Neopíxel ws2812   |
|       3       | SCLK               |    SPI    | CC1101            |
|       4       | CS                 |    SPI    | CC1101            |
|       5       | Botón return/enter |     -     |                   |
|       6       | Botón abajo        |     -     | Cruceta           |
|       7       | Botón derecha      |     -     | Cruceta           |
|       8       | Botón arriba       |     -     | Cruceta           |
|       9       | Botón izquierda    |     -     | Cruceta           |
|      10       | SCL                |    I2C    | Oled SSH1106 1.3" |
|      20       | SDA                |    I2C    | Oled SSH1106 1.3" |
|      21       | MOSI               |    SPI    | CC1101            |
|       0       | GDO0               |     -     | CC1101            |
|      NC       | GDO2               |     -     |                   |

## Protoboard
Si quieres probar el firmware sin comprar la pcb tienes la opción de montarlo sobre una
placa de prototipos. Como el circuito no tiene muchos componentes es fácil (y barato) de
montar.

![Protoboard DIY version](img/diy-breadboard.jpg "Versión sobre protoboard")

Componentes que necesitas:
- placa esp32-c3 supermini (~2€)
- leds neopixel ws2812 (10uds por ~2€)
- módulo cc1101 v2 (~3€)
- pantalla OLED SSD1306 I2C (~2€)
- otros:
    - botones (20uds por ~1€)
    - cables (100uds por ~2€)
    - protoboard (~2€)


El pinout de la placa esp32-c3 supermini es el siguiente:

![ESP32-C3 SuperMini ](img/ESP32-C3-Super-Mini-pinout.jpg "Placa de desarrollo esp32-c3 supermini")

Intentando usar el estándar definido se ha asignado un entorno para hacer versión diy. 
Se pueden cambiar en el fichero "*src/config/io_config.h*" para la definición
`ESP32_C3_SUPERMINI_DIY` creada para ello. Con el esp32-c3 se pueden cambiar los pines
para i2c y spi sin problema.

En este caso la versión escogida para el módulo cc1101 no importa siempre que se tenga
clara la distribución de los pines. Prácticamente todos tienen la misma: en dos filas
juntas, y así no se pueden pinchar directamente en la protoboard porque daría 
cortocircuito entre la fila de arriba y de abajo. Puedes usar cables dupont de macho a
hembra. También se puede hacer por comodidad este adaptador casero:

![alt text](img/adaptador_2x4_protoboard.jpg)

> ⚠️ Sobre las versiones que se pueden comprar hay que tener cuidado con la versión roja 
>    que tiene todos los pines en fila, porque no tienen la separación estándar de 2.54mm
>    entre pines, sino de 1.27mm y no entran en la protoboard.
>   ![alt text](img/as07-m1101s.png)
>   Sí que existe una versión de color verde que cumple los 2.54mm pero está diseñada 
>   para 868 MHz, es más recomendable usar la de 433 MHz.

## Mods
Tanto para la versión r1a como la r2a, al usar el protocolo i2c para la pantalla oled, se
pueden usar estos mismos pines para otros módulos i2c. Se puede desoldar la pantalla y
soldar un conector pinheader de 2.54mm para que la parte hembra quede por detrás:

![Pinheader 2.54mm extra long](img/pinheader_extra_long.png "Pinheader hembra con patillas extralargas")
