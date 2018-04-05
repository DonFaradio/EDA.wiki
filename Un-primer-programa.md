## Un primer programa con EDA44
## Introducción

Hasta ahora estuviste aprendiendo a controlar algunos elementos en forma manual desde la computadora. Conectando un motor o un led a través de una interfase, preparaste y utilizaste los comandos "**Salida Digital**" y "**Activar motor**" del programa Snap for ARduino para, haciendo click sobre ellos con el mouse, encender y apagar dichos elementos.
Ahora te proponemos que realices tu primer programa en Róbotica para hacer que la luz se encienda cuando el programa arranque y se apague sola luego de 3 segundos.

En este tutorial aprenderás a:
* Conectar un led a la computadora (a través de una salida de la interfase) para activarlo y desactivarlo en forma manual.
* Preparar el comando "**Salida Digital**" en el lenguaje Snap para Arduino (S4A) para controlar el led que conectaste (vas a utilizarlo para crear un comando que te permitirá ACTIVAR la salida y otro comando que te permitirá DESACTIVAR la salida).
* Utilizar los comandos que preparaste


## Pasos para controlar un LED en forma automática.

### 1) Conectá un extremo del cable de conexión al módulo LED
### 2) Conectá el otro extremo del cable a la salida S1 de la interfase.
### 3) LISTO

![Conectar LED](https://github.com/DonFaradio/EDA/blob/master/Imagenes/PRIMER%20PROGRAMA%201.png)

### 4) Seguí los pasos necesarios para controlar la salida en forma manual. Si necesitás ayuda, andá a [Control manual de un led con EDA44](https://github.com/DonFaradio/EDA/wiki/Control-manual-de-un-LED).
En el área de trabajo, debería quedar algo así: 

![Area de trabajo 1](https://github.com/DonFaradio/EDA/blob/master/Imagenes/PRIMER%20PROGRAMA%202.png)
### 5) Seleccioná el grupo de comandos "**Control**" haciendo click arriba a la izquierda.

![Comandos de Control](https://github.com/DonFaradio/EDA/blob/master/Imagenes/PRIMER%20PROGRAMA%203.png)

### 6) Arrastrá el "**Esperar 1 segs**" comando   hasta encadenarlo

![Comando Esperar](https://github.com/DonFaradio/EDA/blob/master/Imagenes/PRIMER%20PROGRAMA%204.png)

### 7) Programá el tiempo de encendido

![Tiempo de encendido](https://github.com/DonFaradio/EDA/blob/master/Imagenes/PRIMER%20PROGRAMA%205.png)

### 8) Arrastrá el comando de desactivación hasta que queden los tres pegados

![Insercción del comando de espera](https://github.com/DonFaradio/EDA/blob/master/Imagenes/PRIMER%20PROGRAMA%206.png)

### 9) Agregá el encabezado al programa

![Encabezado del programa](https://github.com/DonFaradio/EDA/blob/master/Imagenes/PRIMER%20PROGRAMA%207.png)

![Activación del programa](https://github.com/DonFaradio/EDA/blob/master/Imagenes/PRIMER%20PROGRAMA%208.png)

## Resumiendo

![Resumiendo](https://github.com/DonFaradio/EDA/blob/master/Imagenes/PRIMER%20PROGRAMA%209.png)