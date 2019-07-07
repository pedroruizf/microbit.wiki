# ¿Qué es micro:bit?
Es una **placa electrónica de control programado** de origen británico muy usada en el sistema educativo de ese país. Una placa de control programado es un dispositivo que a través de un programa actúa de una u otra forma automáticamente.
Algo es automático cuando funciona durante un tiempo por si sólo.

## Partes de una placa de control programado
![Partes elementos de control](https://github.com/pedroruizf/microbit/blob/master/imagenes/entrada-proceso-salida.png)

* **Elementos de proceso (control en sí)**: son los que se van a programar, recibirán datos de los elementos de entrada para decidir que realizar con los elementos de salida. En nuestro caso es Arduino.
* **Elementos de entrada**: serán sensores que se le pueden conectar a nuestro sistema de control, pueden ser: pulsadores, interruptores, finales de carrera, ntc, ldr, etc.
* **Elementos de salida**: van a ser los actuadores, los que va a decidir nuestro programa poner en funcionamiento o parar, como: diodos leds, zumbadores, motores, etc.

## Elementos de micro:bit
Microbit es una placa muy versátil porque consta del elemento de control e incorporados también tiene elementos de entrada (sensores) y de salida (actuadores). Todo ello está acompañando un procesador moderno de 32 bits.

![Partes elementos de control](https://github.com/pedroruizf/microbit/blob/master/imagenes/Microbit.png)

* **Elemento de control**: procesador.
* **Elementos de entrada (sensores)** : brújula, acelerómetro, pulsadores o botones "A" y "B", sensor de temperatura y luz en la matriz de leds.
* **Elemento de salida (actuadores)**: matriz de leds de 5x5.
* **Botón de reset**: reinicia el programa que está en memoria.
* **Alimentación**: podemos alimentar a microbit a través del puerto micro usb o con el conector de baterías.
* **Comunicaciones**: nos podemos conectar a través de Bluetooth y con el ordenador a través del puerto micro usb.
