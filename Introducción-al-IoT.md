# Introducción. 

Tenemos varias maneras de interactuar con un Arduino.   

Desde el momento que conectamos nuestro ordenador a un Arduino para programarlo, usamos el [puerto Serie](https://www.luisllamas.es/arduino-puerto-serie/). A través de él, podremos recibir información en la pantalla y también podremos enviar comandos para realizar ciertas funciones usando el teclado.

Si conectamos al Arduino un [LCD y un teclado](https://www.banggood.com/es/Keypad-Shield-Blue-Backlight-For-Arduino-Robot-LCD-1602-Board-p-79326.html?rmmds=search&cur_warehouse=CN), lo convertimos en un equipo con funcionalidad autónoma. Es decir, lo podremos situar en cualquier lugar sin necesidad de un ordenador, siempre y cuando le suministremos energía que necesita.

# Dispositivos IoT

Si además de llevarlo a cualquier sitio, queremos interactuar con él desde cualquier sitio, tendremos que dotar a nuestro Arduino de un módulo de comunicación que permita conectarlo a Internet.  

Hasta no hace mucho, esto era complicado o no se podía hacer. Sin embargo, a día de hoy conseguir un microcontrolador con un módulo WiFi o Bluetooth integrado es una tarea sencilla y barata. Esos módulos nos permiten conectarnos a un Router o un Teléfono Inteligente y desde ellos a Internet. 

## Microcontroladores WiFi 

Los microcontroladores más famosos en el mundo maker, con la comunicación WiFi integrada, son el [ESP8266](https://www.luisllamas.es/esp8266/) y el [ESP32](https://www.luisllamas.es/esp32/). Dejo aquí una [comparativa ente ambos](https://www.luisllamas.es/comparativa-esp8266-esp32/). En este blog también encontraremos mucha más información sobre Arduino y estos potentes microcontroladores.

Unas placas de desarrollo para ellos, muy bien documentadas y con las que también se puede usar el IDE de Arduino para la programación de código, son la [Adafruit Feather HUZZAH con ESP8266](https://www.adafruit.com/product/2821) y la [Adafruit HUZZAH32](https://www.adafruit.com/product/3405). Pero, tenemos muchas mas [opciones](https://www.luisllamas.es/esp8266-nodemcu/).  

## Arduino MKR

La familia de [Arduino MKR](https://aprendiendoarduino.wordpress.com/category/mkr/) son una serie de placas pensadas principalmente para IoT.  

Para la comunicación WiFi tiene dos componentes principales:  

- La serie U-BLOX [NINA-W10](https://www.u-blox.com/en/product/nina-w10-series) son módulos multiradio (Wi-Fi y Bluetooth) independientes,pequeños y de bajo consumo.  
- El Cryptochip [ECC508](https://www.microchip.com/wwwproducts/en/ATECC508A) se encarga de dar mayor seguridad en la comunicación WiFi.    

Ya no sólo los ordenadores o los teléfonos móviles se conectan a Internet. Pequeños dispositivos con microcontroladores tienen ya esa capacidad a través de varias vías de comunicación, WiFi, Bluetooth, NB-Iot, LoRa, Sigfox, .... 

<p align="center">
<img width="153" height="368" src="https://raw.githubusercontent.com/makers-bierzo/Taller-Arduino-Day-2019/master/Parte_3/Imagenes/dispositivo_iot.png">
</p>

# Plataforma IoT

Ahora que tenemos el dispositivo que se conecta a Internet, parece complicado el enviar y recibir información a la red y, al menos en mi caso, lo es.  

Pero existen [multitud de plataformas](http://pdacontroles.com/esp8266-plataformas-iot/) IoT que nos facilitaran esta tarea y Arduino tiene la suya [propia](https://www.arduino.cc/en/IoT/HomePage).  

Yo definiría una plataforma IoT, muy básicamente, como la aplicación Web que nos permite interactuar con dispositivos IoT de manera sencilla y segura.  

## Thinger  

[Thinger.io](https://thinger.io/) es una plataforma de código abierto española, aunque no lo parezca al entrar en su página web. Ojalá que pronto hagan una versión de esta página en español.

Una plataforma de [código abierto](https://github.com/thinger-io) es aquella que nos da acceso al código sin restricciones. Podemos descargarla e instalarla en nuestra máquina de forma local.  
 
En su tienda podemos comprar una imagen para nuestra [Rasberry pi](https://thinger.io/product/raspberry-pi3-image-thinger-io-server/) y usar la plataforma de forma local por unos 10 euros.

Tienen una documentación bastante extensa en donde podemos ver, por ejemplo, el [hadware](http://docs.thinger.io/arduino/#supported-hardware) que soporta y como hacer [programas](http://docs.thinger.io/arduino/#coding). 

Se puede utilizar su infraestructura en la nube, con dos [dispositivos](https://thinger.io/pricing/) gratuitos y todas estas funciones:  

- Gestion de dispositivos (Devices)  
- Base de datos (Data Buckets)  
- Cuadro de mandos (Dashboards)  
- Alarmas (Endpoints)  
- Comunicación entre dispositivos   

# Internet de las cosas - IoT

<p align="center">
<img width="598" height="398" src="https://raw.githubusercontent.com/makers-bierzo/Taller-Arduino-Day-2019/master/Parte_3/Imagenes/things-2154705_640.jpg">
</p>

Imagen de <a href="https://pixabay.com/es/users/geralt-9301/?utm_source=link-attribution&amp;utm_medium=referral&amp;utm_campaign=image&amp;utm_content=2154705">Gerd Altmann</a> desde <a href="https://pixabay.com/?utm_source=link-attribution&amp;utm_medium=referral&amp;utm_campaign=image&amp;utm_content=2154705">Pixabay</a>

Ahora, usemos ese dispositivo IoT para monitorizar y/o actuar sobre cosas. Una cosa puede ser una bombilla, un coche, una maquina, una puerta, una aspiradora, una planta, una colmena, etcétera. Es decir, cualquier cosa que se nos ocurra. 

Una red de cosas que se conectan a Internet para intercambiar datos, es lo que se denomina el Internet de las cosas o IoT.  

Y uno de sus usos, es el poder interactuar con cualquier cosa, desde cualquier lugar. Pero existen muchos [más](https://programarfacil.com/podcast/aplicaciones-del-iot-reales/).  

## Estructura IoT

<p align="center">
<img width="500" height="501" src="https://raw.githubusercontent.com/makers-bierzo/Taller-Arduino-Day-2019/master/Parte_3/Imagenes/estructura_iot.png">
</p>

# Pasos realizados 

## Primer ejemplo  

1. Crear la cuenta Thinger.io con una cuenta de correo  
2. Crear el dispositivo, necesario para los volcar los programas  

>Estos son los elementos que necesitaremos para cualquier programa con Thinger.io.  
>define USERNAME "your_user_name"  
>define DEVICE_ID "your_device_id"  
>define DEVICE_CREDENTIAL "your_device_credential" 

3. Instalación del arduino IDE - Versión 1.8.8  
4. Instalación de la placa MKR1010 en el gestor de tarjetas - Versión 1.6.20  
>https://www.arduino.cc/en/Guide/MKRWiFi1010

5. Instalación de la Libreria WiFiNINA
>Programa - Incluir libreria - Administrar Bibliotecas - Versión 1.3.0

6. Instalación de la Librería de Thinger.io
>Programa - Incluir libreria - Administrar Bibliotecas - Buscar WiFiNINA - Versión 2.9.2

7. Cargamos el ejemplo  
>https://thinger.io/new-integration-arduino-mkr-1010-wifi/

## Segundo ejemplo

1. Instalar librería DHT de Adafruit con Library Manager

2. Instalar librería Adafruit_sensor con librería zip

3. Cargar el ejemplo. Enlace directo a los programas.  
>https://github.com/makers-bierzo/Taller-Arduino-Day-2019/tree/master/Parte_3/Source

4. Enlace directo a los recursos  
>https://github.com/makers-bierzo/Taller-Arduino-Day-2019/tree/master/Parte_3/Recursos

5. Crear el Dashboard  
>http://docs.thinger.io/console/#dashboards

6. Añadir Widget  
>http://docs.thinger.io/console/#dashboards-add-a-display-widget

# Enlaces de interes  

Blog de Luis Llamas  
>https://www.luisllamas.es/

Blog de Luis del Valle  
>https://programarfacil.com/

Objetos conectados en la hora maker  
>https://www.youtube.com/playlist?list=PLpkTjX0NHWlaoewtgqKyI5CrpdRdzxsXB


