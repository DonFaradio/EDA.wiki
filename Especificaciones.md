# Especificaciones técnicas

## Introducción

EDA tiene como objetivo suministrar al usuario una plataforma didáctica fácil de usar, de bajo costo de fabricación, operación y mantenimiento, y elevada robustez.

## Circuito impreso

![PCB_1](https://github.com/DonFaradio/EDA/blob/master/Imagenes/PCB_1.jpg)

El circuito impreso es un diseño de dos capas, fabricado en un proveedor de PCB estándar de la industria. Puede ser solicitado a mayoristas nacionales o extranjeros, y el costo por unidad es inversamente proporcional a la cantidad de unidades a fabricar (el mínimo que realizan los proveedores locales es de 10 unidades).

Completamente ensamblado cumple la función de “shield” de la placa Arduino, y permite agregar un opcional de Puente H para manejar motores de mayor consumo. En caso de no ser necesaria, puede anularse dicha funcionalidad por medio de jumpers.

![PCB_3](https://github.com/DonFaradio/EDA/blob/master/Imagenes/PCB_3.jpg)

El circuito tiene cuatro entradas y cuatro salidas del tipo RJ45, con una disposición de contactos detallada en la sección “Conectores” de este documento.

La alimentación de la interfaz se puede realizar a través del conector USB del Arduino (en caso de no utilizar Puente H) o a través del conector Vin del Arduino con una fuente o batería de 9-12Vcc (en caso de utilizar Puente H).

## Gabinete

![Gabinete_1](https://github.com/DonFaradio/EDA/blob/master/Imagenes/Gabinete_1.jpg)

El gabinete es un diseño compuesto por tres pares de tapas de acrílico de 5mm que se ensamblan de manera encastrable, sin necesidad de tornillería.

Las tapas de acrilico han sido producidas con el método de construcción de corte láser, sin embargo se provee una plantilla (en formato PDF) en escala 1:1 para imprimir y copiar las mismas en cualquier material y con herramientas hogareñas.

## Conectores

Se estableció una norma de conectividad basada en conectores y cables de red del tipo
ethernet, con fichas RJ-45 de 8 contactos. La norma detallada es eléctricamente compatible
con los cables y conectores de red tipo ethernet disponibles en el mercado.

### Conector RJ45

| PIN |    SEÑAL    |
|-----|------------:|
|  1  | GND         |
|  2  | Digital IN  |
|  3  | Digital OUT |
|  4  | Motor +     |
|  5  | Analog IN   |
|  6  | Motor -     |
|  7  | Servo/PWM   |
|  8  | VCC         |

### Tabla de asignaciones Conectores – Arduino

| Arduino | EDA             | S1 | S2 | S3 | S4 | E1 | E2 | E3 | E4 |
|---------|-----------------|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|
| D0      | s/uso (RX)      |    |    |    |    |    |    |    |    |
| D1      | s/uso (TX)      |    |    |    |    |    |    |    |    |
| D2      | Digital IN 2    |  2 |    |  2 |    |    |    |    |    |
| D3      | Digital IN 3    |    |  2 |    |  2 |    |    |    |    |
| D4      | Servo/PWM 4     |  7 |    |  7 |    |  7 |    |  7 |    |
| D5      | Motor 1 +       |  4 |  4 |    |    |  4 |  4 |    |    |
| D6      | Motor 2 +       |    |    |  4 |  4 |    |    |  4 |  4 |
| D7      | Motor 1 -       |  6 |  6 |    |    |  6 |  6 |    |    |
| D8      | Motor 2 -       |    |    |  6 |  6 |    |    |  6 |  6 |
| D9      | Servo/PWM 9     |    |  7 |    |  7 |    |  7 |    |  7 |
| D10     | Digital OUT 10  |  3 |    |    |    |  3 |    |    |    |
| D11     | Digital OUT 11  |    |  3 |    |    |    |  3 |    |    |
| D12     | Digital OUT 12  |    |    |  3 |    |    |    |  3 |    |
| D13     | Digital OUT 13  |    |    |    |  3 |    |    |    |  3 |
| A0      | Analog IN 0     |  5 |    |    |    |  5 |    |    |    |
| A1      | Analog IN 1     |    |  5 |    |    |    |  5 |    |    |
| A2      | Analog IN 2     |    |    |  5 |    |    |    |  5 |    |
| A3      | Analog IN 3     |    |    |    |  5 |    |    |    |  5 |
| A4      | Analog IN 4     |    |    |    |    |  2 |    |  2 |    |
| A5      | Analog IN 5     |    |    |    |    |    |  2 |    |  2 |