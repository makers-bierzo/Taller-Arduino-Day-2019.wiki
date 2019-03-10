# Introducción. 

Tenemos varias maneras de interactuar con un Arduino. 

La más básica, con un ordenador a través de su puerto serie. Podemos recibir información en la pantalla y también podremos enviar comandos para realizar ciertas funciones.

[Puerto Serie](https://www.luisllamas.es/arduino-puerto-serie/)

Si conectamos al Arduino un LCD, como dispositivo de salida para ver la información, y a un teclado, como dispositivo de entrada para introducir datos, lo convertimos en un equipo con funcionalidad autónoma. Es decir, lo podremos situar en cualquier lugar sin necesidad de un ordenador, siempre y cuando le suministremos energía que necesita.

[Ejemplo de teclado y LCD](https://www.banggood.com/es/Keypad-Shield-Blue-Backlight-For-Arduino-Robot-LCD-1602-Board-p-79326.html?rmmds=search&cur_warehouse=CN)

# Dispositivos IoT

Si además de llevarlo a cualquier sitio, queremos interactuar con él desde cualquier sitio, tendremos que dotar a nuestro Arduino de un módulo de comunicación que permita conectarlo a Internet. 

Hasta no hace mucho, esto era complicado o no se podía hacer. Sin embargo, a día de hoy conseguir un microcontrolador con un módulo WiFi o Bluetooth integrado es una tarea sencilla y barata. Esos módulos nos permiten conectarnos a un Router o un Teléfono Inteligente y desde ellos a Internet. 

![Dispositivo IoT](https://raw.githubusercontent.com/makers-bierzo/Taller-Arduino-Day-2019/master/Parte_3/Imagenes/dispositivo_iot.png)  


# Plataforma IoT

Ahora que tenemos el dispositivo que se conecta a Internet, parece complicado el enviar y recibir información a la red y lo es si lo intentamos por nosotros mismos, al menos en mi caso. 

Pero existen multitud de plataformas IoT que nos facilitaran esta tarea. Yo definiría una plataforma IoT, muy básicamente,  como la aplicación Web que nos permite interactuar con dispositivos IoT de manera sencilla y segura.

# Internet de las cosas - IoT

Ahora usemos ese dispositivo IoT para monitorizar y actuar sobre cosas. Una cosa puede ser una bombilla, un coche, una maquina, un espejo, una aspiradora, una planta, un animal… ,cualquier cosa. 

Pues entramos en lo que se denomina el Internet de las cosas o IoT, que podemos considerar como una red de objetos físicos que se conectan a Internet para intercambiar datos.

En resumen, con el Internet de las cosas, podremos interactuar con cualquier cosa, desde cualquier lugar.
