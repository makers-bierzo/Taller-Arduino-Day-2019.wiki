# Introducción. 

Tenemos varias maneras de interactuar con un Arduino. 

La más básica, con un ordenador a través de su puerto serie. Podemos recibir información en la pantalla y también podremos enviar comandos para realizar ciertas funciones usando el teclado.

[Puerto Serie](https://www.luisllamas.es/arduino-puerto-serie/)

Si conectamos al Arduino un LCD, como dispositivo de salida para ver la información, y a un teclado, como dispositivo de entrada para introducir datos, lo convertimos en un equipo con funcionalidad autónoma. Es decir, lo podremos situar en cualquier lugar sin necesidad de un ordenador, siempre y cuando le suministremos energía que necesita.

[Ejemplo de teclado y LCD](https://www.banggood.com/es/Keypad-Shield-Blue-Backlight-For-Arduino-Robot-LCD-1602-Board-p-79326.html?rmmds=search&cur_warehouse=CN)

# Dispositivos IoT

Si además de llevarlo a cualquier sitio, queremos interactuar con él desde cualquier sitio, tendremos que dotar a nuestro Arduino de un módulo de comunicación que permita conectarlo a Internet. 

Hasta no hace mucho, esto era complicado o no se podía hacer. Sin embargo, a día de hoy conseguir un microcontrolador con un módulo WiFi o Bluetooth integrado es una tarea sencilla y barata. Esos módulos nos permiten conectarnos a un Router o un Teléfono Inteligente y desde ellos a Internet. 

![Dispositivo IoT](https://raw.githubusercontent.com/makers-bierzo/Taller-Arduino-Day-2019/master/Parte_3/Imagenes/dispositivo_iot.png)  

Ya no sólo los ordenadores o los teléfonos móviles se conectan a Internet. Pequeños dispositivos con microcontroladores tienen ya esa capacidad a través de varias vías de comunicación, WiFi, Bluetooth, NB-Iot, LoRa, Sigfox, .... 

## Arduino MKR

La familia de Arduino MKR son una serie de placas con un factor de forma diferente al de Arduino mucho más pequeño y basados todos en el microcontrolador de 32 bits de Atmel SAMD21. Estas placas están pensadas principalmente para IoT.  

[Familia MKR](https://aprendiendoarduino.wordpress.com/category/mkr/)

El objetivo de la placa MKR 1010 WiFi es acelerar y simplificar la creación de prototipos de aplicaciones de IoT basadas en WiFi, gracias a la flexibilidad del módulo ESP32 y su bajo consumo de energía.

La placa de desarrollo esta compuesta por el microcontrolador ARM SAMD21 Cortex-M0 de 32bit y baja potencia. Y para la comunicación WiFi tiene dos componentes principales:

- U-BLOX NINA-W10 Series Low Power 2.4GHz IEEE® 802.11 b/g/n Wi-Fi  
- ECC508 Crypto Authentication  

La serie NINA-W10 son módulos multiradio (Wi-Fi y Bluetooth) independientes y pequeños.  
[Datasheet NINA-W10](https://www.u-blox.com/en/product/nina-w10-series)

El Cryptochip ECC508 se encarga de la seguridad en la comunicación WiFi.  
[Datasheet ECC508](https://www.microchip.com/wwwproducts/en/ATECC508A)

Todas estas características hacen de esta placa la opción preferida para los proyectos emergentes impulsados por batería de IoT en una forma compacta.

## Otras Opciones: 

Otras placas de desarrollo para comunicaciones WiFi, con las que también se puede usar el IDE de Arduino para la programación de código son:  

Placa de desarrollo para el ESP8266:  
[Adafruit Feather HUZZAH with ESP8266](https://www.adafruit.com/product/2821)

Placa de desarrollo para el ESP32:  
[Adafruit HUZZAH32](https://www.adafruit.com/product/3405)

Muy recomendables por la cantidad de información que proporciona Adafruit para aprender a usarlas.  

[Comparativa ESP8266 frente a ESP32](https://www.luisllamas.es/comparativa-esp8266-esp32/)  
En este blog también encontraremos mucha información sobre como usarlos.

# Plataforma IoT

Ahora que tenemos el dispositivo que se conecta a Internet, parece complicado el enviar y recibir información a la red y lo es si lo intentamos por nosotros mismos, al menos en mi caso. 

Pero existen multitud de plataformas IoT que nos facilitaran esta tarea. Yo definiría una plataforma IoT, muy básicamente,  como la aplicación Web que nos permite interactuar con dispositivos IoT de manera sencilla y segura.

# Internet de las cosas - IoT

Ahora usemos ese dispositivo IoT para monitorizar y actuar sobre cosas. Una cosa puede ser una bombilla, un coche, una maquina, un espejo, una aspiradora, una planta, un animal… ,cualquier cosa. 

Pues entramos en lo que se denomina el Internet de las cosas o IoT, que podemos considerar como una red de objetos físicos que se conectan a Internet para intercambiar datos.

En resumen, con el Internet de las cosas, podremos interactuar con cualquier cosa, desde cualquier lugar.
