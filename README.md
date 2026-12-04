# Proyecto_Final
# Control de Acceso RFID con Arduino

Sistema de control de acceso que lee tarjetas RFID, valida permisos contra una tarjeta MicroSD y acciona un servomotor para abrir una puerta. Todo queda registrado con fecha y hora real en un archivo.

## Datos de los estudiantes
Genaro Pancaldo
53174
2R11
GenaPancaldo 
genaro.pancaldo@alumnos.frm.utn.edu.ar

Facundo Ponzo
53178
2R11
Facundo811
facundo.ponzo@alumnos.frm.utn.edu.ar

## ¿Qué hace?
* **Valida accesos:** Lee el UID de la tarjeta y revisa si está guardado en `usuarios.txt` dentro de la SD. Si coincide, mueve el servo a 90° por 3 segundos.
* **Guarda un historial:** Cada lectura (permitida, denegada o manual) se anota en `registro.txt` con la hora del módulo RTC.
* **Se administra por Monitor Serie (9600 baudios):**
  * **`A` / `a`:** Abre la puerta manualmente.
  * **`R` / `r`:** Entra en modo gestión por 15 segundos. Si pasas una tarjeta nueva la registra; si ya existía, la borra.

## Conexiones (Arduino Uno)

El lector RFID y la MicroSD van en paralelo sobre el bus SPI (pines 11, 12 y 13), cada uno con su propio pin de selección:

* **RFID RC522:** `SDA` -> D10 | `SCK` -> D13 | `MOSI` -> D11 | `MISO` -> D12 | `RST` -> D9 | `3.3V` -> 3.3V *(no conectar a 5V)*
* **MicroSD:** `CS` -> D4 | `SCK` -> D13 | `MOSI` -> D11 | `MISO` -> D12 | `VCC` -> 5V
* **LCD 16x2 I2C:** `SDA` -> A4 | `SCL` -> A5 | `VCC` -> 5V
* **RTC DS1302:** `CLK` -> D6 | `DAT` -> D7 | `RST` -> D8 | `VCC` -> 5V
* **Servomotor:** `Señal` -> D3 | `VCC` -> 5V

*(Todas las tierras `GND` van unidas entre sí).*

## Librerías usadas
Además de las librerias nativas (`SPI`, `SD`, `Servo`), se necesita instalar desde el IDE de Arduino:
* `MFRC522`
* `LiquidCrystal I2C`
* `Rtc by Makuna`

## Archivos en la SD
El código crea dos archivos automáticamente en la raíz de la memoria:
* `usuarios.txt`: Lista de UIDs habilitados.
* `registro.txt`: Log con formato `DD/MM/AAAA HH:MM:SS | UID: XX XX XX XX | ESTADO`.

