# Control con sensores
Este es un modelo de actividad para ser realizado por los alumnos en un entorno tipo aula.


## Introducción
En actividades anteriores programaste el comportamiento de luces. Ahora te proponemos que incluyas en tu proyecto distintos tipos de sensores, como los de las figuras, para hacer que no sólo las luces, sino también motores y algunos otros elementos, respondan a ellos.

![Pulsador, potenciómetro y sensor magnético.](https://github.com/DonFaradio/EDA/blob/master/Imagenes/CONTROL%20SENSORES%201.png)

## Actividad: Control de luces con pulsadores

1) Para comenzar te proponemos que hagas un programa que permita controlar el encendido de una luz con un pulsador.
2) También, ´podés agregar otro pulsador y hacer un programa para que un pulsador encienda la luz y otro lo apague
3) Agregando más luces y, si querés, más pulsadores, podés inventar las combinaciones que quieras. Probalo y contanos qué y cómo lo hiciste.


## Actividad: Control de motores con sensores

En este video se muestra elcontrol del encendido de un motor con un potenciómetro y luego con un sensor magnético.

[![Video Youtube](https://github.com/DonFaradio/EDA/blob/b8f4c015af1d632911dfbfd412f46c39ce6740ee/Imagenes/CONTROL%20SENSORES%202.png)](https://youtu.be/YsoKgJzGtbA)

Se puede observar que el sensor magnético está conectado a la entrada 1 y el motor a la salida 1.
En la figura se puede ver una representación del conexionado. El motor recibe señales que salen del sistema de control (la computadora más la interfase) a través del a salida 1. El sensor envía al sistema, información sobre si hay un imán cerca o no. Esta información ingresa al sistema a través de la entrada 1 de la interfase, a través de la interfase a la computadora y el programa toma las decisiones para mandar las órdenes al resto del sistema. 

![Conexionado de motor con sensores](https://github.com/DonFaradio/EDA/blob/master/Imagenes/CONTROL%20SENSORES%203.png)

En base a esta información, te proponemos que, conectando este vehículo a la interfase, hagas un programa que mueva el auto constantemente entre dos estaciones separadas entre sí por 30 centímetros.

![Vehículo](https://github.com/DonFaradio/EDA/blob/master/Imagenes/CONTROL%20SENSORES%204.png)

### Sugerencia:

Te puede convenir poner un sensor magnético en cada extremo (cada “estación”) y un imán en el auto.

_¿Cómo es el programa que hiciste para controlar el auto?_

_Dibujá cómo es el sistema del auto con los sensores._


## Actividad: Luz de “marcha atrás”

En la mayoría de los vehículos se conecta una luz para que indique cuando va marcha atrás.
Ahora te proponemos que lo hagas en este sistema.