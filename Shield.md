# Shield EDA

## Introducción

La distribución de entradas y salidas está organizada para utilizar la configuración del entorno de desarrollo Snap for Arduino en base al firmware Firmata.

En la siguiente información se podrá notar que, si bien en el impreso del acrílico de la interfase, aparece identificado sólo un conjunto acotado de conexiones, en realidad, en los distintos conectores está disponible la totalidad de las líneas de entrada/salida de la placa Arduino.

## Estructura

Si bien la distribución de entradas y salidas está organizada para utilizar la configuración del lenguaje de programación Snap for Arduino en base al firmware Firmata, cuando se utilizan otros lenguajes se pueden aprovechar las distintas funciones de las líneas de entrada/salidas convencionales (por ejemplo, PWM en las salidas digitales).

En función de esto, la estructura general de la placa es la siguiente.

(diagrama de bloques EDA)
(diagrama puente H)

## Tabla de asignaciones de señales a las entradas y salidas de la EDA44

(tabla e imagen de entradas y de salidas)

## ¿Dónde están los pines?

Si uno desea realizar un proyecto utilizando las líneas de entrada salida analógicas y digitales, puede disponer de ellas ya que están presentes
distribuidas entre los conectores RJ45 según la siguiente tablas.

| Entradas/Salidas Analógicas | Conectores y pines |
|---------------------|-------------------:|
| Analog 0 | Pin 5 S1 |
| Analog 1 | Pin 5 S2 |
| Analog 2 | Pin 5 S3 |
| Analog 3 | Pin 5 S4 |
| Analog 4 | Pin 2 E1 y E3 |
| Analog 4 | Pin 2 E2 y E4 |

| Alimentación | Conectores y pines |
|---------------------|-------------------:|
| 5 Vcc | Pin 8 en todos los conectores |
| GND | Pin 1 en todos los conectores |

| Entradas/Salidas Digitales | Conectores y pines |
|---------------------|-------------------:|
| Digital 0 | Sin uso (RX de Arduino) |
| Digital 1 | Sin uso (TX de Arduino) |
| Digital 2 | Pin 2 S1 y S3 |
| Digital 2 | Pin 2 S1 y S3 |
| Digital 2 | Pin 2 S1 y S3 |
| Digital 2 | Pin 2 S1 y S3 |
| Digital 2 | Pin 2 S1 y S3 |
| Digital 2 | Pin 2 S1 y S3 |
| Digital 2 | Pin 2 S1 y S3 |
| Digital 2 | Pin 2 S1 y S3 |
| Digital 2 | Pin 2 S1 y S3 |



(documento original en (Google Drive)[https://drive.google.com/drive/folders/1wcqcD8GU1iFBlDPcdIDM6Jt9FgfWZ0di]