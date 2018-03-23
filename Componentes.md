# Componentes, Dispositivos y Sistemas

El sistema EDA está pensado para ser utilizado en distintos niveles de integración y complejidad. 

Con niveles de integración, nos referimos a diversos niveles de organización de los **sistemas** que se pueden diseñar y construir o analizar para las distintas actividades pedagógicas. 

## Componentes

Podemos comenzar por citar el nivel de organización más bajo, llamado **componente**. Son los bloques mímimos que cumplen funciones básicas de entrada y salida en el sistema EDA.

Por ejemplo:

* Motores
* LEDs
* Servos
* Sensores
* Pulsadores
* Potenciómetros

En el sistema EDA, los distintos **componentes** vienen integrados con una caja de instalación tipo RJ45 estándar para facilitar su conexión:

<p align=center><img src="https://github.com/DonFaradio/EDA/blob/master/Imagenes/CAJA_MOTOR.jpg" width="150"/> <img src="https://github.com/DonFaradio/EDA/blob/master/Imagenes/CAJA_LED.jpg" width="150"/> <img src="https://github.com/DonFaradio/EDA/blob/master/Imagenes/CAJA_SERVO.jpg" width="150"/></p> <p align=center><img src="https://github.com/DonFaradio/EDA/blob/master/Imagenes/CAJA_SENSOR.jpg" width="150"/> <img src="https://github.com/DonFaradio/EDA/blob/master/Imagenes/CAJA_PULSADOR.jpg" width="150"/> <img src="https://github.com/DonFaradio/EDA/blob/master/Imagenes/CAJA_POTE.jpg" width="150"/></p>

Los componentes ejemplificados en la presente documentación sirven como referencia; pueden integrarse a EDA todo tipo de componentes adicionales:

* Pantallas
* Sensores táctiles
* Relés
* Solenoides

## Dispositivos

Subiendo un escalón en la escala de integración encontramos el nivel **dispositivo**, basado en uno o más **componentes** como los mencionados más arriba, sumado a elementos constructivos formales. Al poseer una construcción física asociada con aplicaciones reales resultan más significativos para los alumnos.

Por ejemplo:

* Vehículos
* Calesitas
* Barreras
* Semáforos
* Grippers
* Cintas transportadoras

En ese sentido, si bien el control de un motor y el de una calesita es el mismo, resulta diferente la percepción del problema por parte de los alumnos a la hora de encarar las actividades:

<p align=center><img src="https://github.com/DonFaradio/EDA/blob/master/Imagenes/DISP_MOVIL.jpg" width="200"/> <img src="https://github.com/DonFaradio/EDA/blob/master/Imagenes/DISP_CALESITA.jpg" width="200"/></p><p align=center><img src="https://github.com/DonFaradio/EDA/blob/master/Imagenes/DISP_GRIPPER.jpg" width="200"/> <img src="https://github.com/DonFaradio/EDA/blob/master/Imagenes/DISP_CINTA.jpg" width="200"/></p>

En otras palabras, una calesita y una cinta transportadora son percibidas como **dispositivos** diferenciados, a pesar de estar compuestas eléctricamente por el mismo **componente** motor.

## Sistemas

Un tercer nivel está representado por **sistemas** constituidos por diversos **dispositivos** relacionados entre sí. 

Por ejemplo: 

* Cabina de peaje (barrera, pulsador y luces)
* Línea de producción (cinta transportadora, pulsadores, grippers)
* Paso a nivel (barrera, semáforo y sonido)
* Juego de un parque de diversiones (calesita, molinete, luces).

A continuación podemos apreciar el ejemplo de un **sistema** estación de peaje que integra, como **dispositivos**, un vehículo (basado en un **componente** motor), una barrera (basada en un **componente** servo), un LED rojo, uno verde, y dos sensores magnéticos.

<p align=center><img src="https://github.com/DonFaradio/EDA/blob/master/Imagenes/SIST_peaje1.jpg" width="350"/></p><p align=center> <img src="https://github.com/DonFaradio/EDA/blob/master/Imagenes/SIST_peaje2.jpg" width="350"/></p>

Uno de los sensores tiene por función detectar la llegada del vehículo a la barrera (situación que se ilustra en la primera foto) y el otro, la de detectar el pasaje completo del vehículo por la barrera lo que se puede observar en la segunda.

Para facilitar la detección de estos eventos por parte de los **componentes** sensores, se ha incluido en el **dispositivo** vehículo un imán más potente que los convencionales que suelen utilizarse con los sensores magnéticos.

Si se desea incluir algún elemento que permita dar cuenta de la acción del conductor (pagar, presentar un ticket frente a un lector, retirar un ticket) para que se habilite la barrera, puede incluirse un **componente** pulsador.

## Jerarquías

Tal como mencionamos en otros documentos, este tipo de sistemas puede plantearse como un objetivo de llegada a modo de proyecto o como punto de partida para que, a partir del análisis de un sistema “complejo” pueda identificarse la estructura de dicho sistema y reconocer los distintos elementos para comenzar el abordaje de cada uno de ellos.

En base a concebir esta manera de analizar la integración de los sistemas, se puede ir construyendo una manera de representar dicha organización por medio de lo que podemos denominar “diagramas jerárquicos”. 

<p align=center><img src="https://github.com/DonFaradio/EDA/blob/master/Imagenes/SIST_Jerarquias1.svg"/></p>

En correlación con los niveles de integración de los sistemas a nivel de “hardware”, es posible también hablar de niveles de integración en el software. 

En ese sentido, es posible, en muchos casos, pensar a los programas como módulos que se van articulando entre sí, para formar productos de creciente complejidad.
