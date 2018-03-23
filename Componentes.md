# Componentes, Dispositivos y Sistemas

El sistema EDA está pensado para ser utilizado en distintos niveles de integración y complejidad.

Con niveles de integración, nos referimos a diversos niveles de organización de los sistemas que se pueden diseñar y construir o analizar para las distintas actividades pedagógicas. 

## Componentes

Como primer ejemplo, podemos citar el nivel de organización más bajo que podríamos llamar **componente**. Es el caso de los motores, LEDs, servos y sensores de distintos tipos tales como pulsadores, sensores magnéticos, y potenciométricos. En el sistema EDA, los distintos componentes vienen integrados con una caja de instalación tipo RJ45 estándar para facilitar su conexión.

## Dispositivos

Subiendo un escalón en la escala de integración, podemos encontrar el nivel que podríamos llamar **dispositivo** y que incluye, por ejemplo, a los vehículos, calesitas, barreras, semáforos o cintas transportadoras, entre otros.

Se trata de elementos basados en uno o más **componentes** como los mencionados más arriba, pero que cumple una función concreta que generalmente puede ser asociada con una aplicación real y, por ello resulta más significativo para los alumnos.

En ese sentido, si bien el control de un motor y el de una calesita es el mismo, resulta diferente la percepción del problema por parte de los alumnos a la hora de encarar las actividades.

## Sistemas

Un tercer nivel está representado por **sistemas** constituidos por diversos **dispositivos** relacionados entre sí. 

Por ejemplo: una cabina de peaje (barrera, pulsador y luces), una estación de selección de piezas de una celda de producción (cinta transportadora, pulsadores, grippers), un paso a nivel (en el que se integra una barrera, con luces y con sonido), un juego de un parque de diversiones (formado por una calesita, un molinete para controlar el paso de las personas y un juego de luces para indicar si es el momento de ingreso del público, de juego propiamente dicho o de salida).

En las figuras podemos apreciar el ejemplo de una estación de peaje que integra, como **dispositivos**, un vehículo (basado en un motor), una barrera (basada en un servo), una luz roja, una verde, y dos sensores magnéticos. Uno de los sensores tiene por función detectar la llegada del vehículo a la barrera (situación que se ilustra en la figura superior) y el otro, la de detectar el pasaje completo del vehículo por la barrera lo que se puede observar en la foto inferior.   Para facilitar la detección de estos eventos por parte de los sensores, se ha incluido en el vehículo un imán más potente que los convencionales que suelen utilizarse con los sensores magnéticos. 
Si se desea incluir algún elemento que permita dar cuenta de la acción del conductor (pagar, presentar un ticket frente a un lector, retirar un ticket) para que se habilite la barrera, puede incluirse un pulsador.

Tal como mencionamos en otros documentos, este tipo de sistemas puede plantearse como un objetivo de llegada a modo de proyecto o como punto de partida para que, a partir del análisis de un sistema “complejo” pueda  identificarse la estructura de dicho sistema y reconocer los distintos elementos para comenzar el abordaje de cada uno de ellos.

En base a concebir esta manera de analizar la integración de los sistemas, se puede ir construyendo una manera de representar dicha organización por medio de lo que podemos denominar “diagramas jerárquicos”. 

|Accesorio|Dispositivo|Sistema|
|---|---|---|

En correlación con los niveles de integración de los sistemas a nivel de “hardware”. Es posible también hablar de niveles de integración en el software. 
En ese sentido, es posible, en muchos casos,  pensar a los programas como constituidos por módulos que se van articulando entre sí, para formar productos de creciente envergadura.
