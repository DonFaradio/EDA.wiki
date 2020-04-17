# Shield EDA

## Introducción

La distribución de entradas y salidas está organizada para utilizar la configuración del entorno de desarrollo Snap for Arduino en base al firmware Firmata.

En la siguiente información se podrá notar que en el impreso del PCB y el gabinete de la interfase aparece identificado sólo un conjunto acotado de conexiones. En realidad, en los distintos conectores está disponible la totalidad de las líneas de entrada/salida de la placa Arduino.

## Estructura

Si bien la distribución de entradas y salidas está organizada para utilizar la configuración del lenguaje de programación Snap for Arduino en base al firmware Firmata, cuando se utilizan otros lenguajes se pueden aprovechar las distintas funciones de las líneas de entrada/salidas convencionales (por ejemplo, PWM o servo en las salidas digitales).

En función de esto, la estructura general de la placa es la siguiente:

(diagrama de bloques EDA)

El puente H, a su vez, interviene en EDA en la siguiente manera:

![Pinout Puente H](https://github.com/DonFaradio/EDA/blob/master/Imagenes/Pinout_Puente_H.svg)

## Tabla de asignaciones de señales a las entradas y salidas de EDA

La información detallada a continuación está basada en la norma ethernet EIA/TIA-568-B, que es la más utilizada en el ambiente de la informática y las comunicaciones. En la siguiente tabla encontraremos la correlación entre los cables RJ45, los pines de EDA, y las cajas de accesorios:

| Conector | 568B (EDA) | Caja RJ45 EDA |
|----------|:----------:|:------------:|
| 1 (GND) | Blanco/Naranja | Azul |
| 2 (Ain) | Naranja | Naranja |
| 3 (Dout) | Blanco/Verde | Negro |
| 4 (Motor+) | Azul | Rojo |
| 5 (Ain) | Blanco/Azul | Verde |
| 6 (Motor-) | Verde | Amarillo |
| 7 (Servo) | Blanco/Marrón | Marrón |
| 8 (5V) | Marron | Blanco |
|   | <img src="https://github.com/DonFaradio/EDA/blob/master/Imagenes/TIA568B.png" width="250"/> | [<img src="https://github.com/DonFaradio/EDA/blob/master/Imagenes/Hardware/pinout_caja.png" width="250"/>](https://github.com/DonFaradio/EDA/wiki/Shield#distribuci%C3%B3n-de-las-se%C3%B1ales-en-las-cajas-rj45) |

A continuación encontraremos la disposición de entradas y salidas de EDA:

![PCB_4](https://github.com/DonFaradio/EDA/blob/master/Imagenes/Hardware/eda_con_uno.png)

## ¿Dónde están los pines?

Si uno desea realizar un proyecto utilizando las líneas de entrada salida analógicas y digitales, puede disponer de ellas ya que están presentes distribuidas entre los conectores RJ45 según las siguientes tablas:

| Entradas/Salidas Analógicas | Ficha RJ45 | Puertos EDA |
|---------------------|--------------------|-----------:|
| Analog 0 | Pin 5 | S1 |
| Analog 1 | Pin 5 | S2 |
| Analog 2 | Pin 5 | S3 |
| Analog 3 | Pin 5 | S4 |
| Analog 4 | Pin 2 | E1 y E3 |
| Analog 5 | Pin 2 | E2 y E4 |

| Entradas/Salidas Digitales | Ficha RJ45 | Puertos EDA |
|---------------------|-------------------|-----------:|
| Digital 0 | Sin uso | (RX de Arduino) |
| Digital 1 | Sin uso | (TX de Arduino) |
| Digital 2 | Pin 2 | S1 y S3 |
| Digital 3 | Pin 2 | S2 y S4 |
| Digital 4 | Pin 7 | E1 y E3; S1 y S3 |
| Digital 5 | Pin 4 | E1 y E2; S1 y S2 |
| Digital 6 | Pin 4 | E3 y E4; S3 y S4 |
| Digital 7 | Pin 6 | E1 y E2; S1 y S2 |
| Digital 8 | Pin 6 | E3 y E4; S3 y S4 |
| Digital 9 | Pin 7 | E2 y E4; S2 y S4 |
| Digital 10 | Pin 3 | S1 |
| Digital 11 | Pin 3 | S2 |
| Digital 12 | Pin 3 | S3 |
| Digital 13 | Pin 3 | S4 |

| Entradas/Salidas Digitales | Ficha RJ45 | Puertos EDA |
|---------------------|-------------------|-----------:|
| 5 Vcc | Pin 8 | todos los conectores |
| GND | Pin 1 | todos los conectores |

## Distribución de las señales en los cables

Para la utilización de EDA, decidimos aprovechar los cables UTP para redes informáticas disponibles en el mercado por la facilidad de conseguirlos y su bajo costo.

Cabe aclarar que para que EDA funcione correctamente debemos tener en cuenta que hay que utilizar cables armados que tengan los 8 contactos cableados.

## Distribución de las señales en las cajas RJ45

Para conectar componentes como motores, LEDs, pulsadores, sensores, actuadores, etc. EDA utiliza cajas de instalación RJ45 como la mostrada en la imagen. Allí indica a qué pin de cable ethernet corresponde cada borne y la función o señal de los mismos.

[![Pinout Caja RJ45](https://github.com/DonFaradio/EDA/blob/master/Imagenes/Hardware/pinout_caja.png)](https://raw.githubusercontent.com/DonFaradio/EDA/master/Imagenes/Hardware/pinout_caja.png)

Por ejemplo, si conectásemos un LED simple a la primer salida de EDA, de la siguiente manera:

![Ejemplo LED](https://github.com/DonFaradio/EDA/blob/master/Imagenes/Hardware/conexion_LED.png)

Estaríamos realizando el siguiente circuito:

![Pinout LED](https://github.com/DonFaradio/EDA/blob/master/Imagenes/Hardware/pinout_led.png)