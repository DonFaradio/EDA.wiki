# Software

## Introducción

Para el trabajo con el sistema EDA, es válida la utilización de cualquier entorno de desarrollo compatible con Arduino. Los siguientes han sido probados y funcionan satisfactoriamente con EDA:

- mBlock
- IDE Arduino
- S4A
- Puredata

## mBlock

EDA permite la utilización de [mBlock](http://www.mblock.cc/) (versión 3) como entorno de desarrollo. mBlock 3 es un entorno visual de programación basado en [Scratch2](http://scratch.mit.edu/) y desarrollado por [Makeblock](http://www.makeblock.com/) para su línea de soluciones de robótica. Recomendamos el uso de mBlock 3 por varios motivos:

* Entorno de desarrollo en bloques, basado en Scratch2
* Compatible con proyectos .sb2, como los disponibles en la [comunidad de Scratch](http://scratch.mit.edu/explore/)
* Permite programación en tiempo real (con consola de monitoreo)
* Permite programación en modo autónomo (modo Arduino)
* Soporte de gran diversidad de sensores y actuadores a través de extensiones

mBlock 3 es software multiplataforma, libre y gratuito, y está disponible para la descarga en su [sitio web](http://www.mblock.cc/).

### Extensión EDA para mBlock

Para poder utilizar EDA con mBlock 3, recomendamos instalar la extensión correspondiente. La misma puede ser descargada desde el administrador de extensiones de la aplicación (menú *Extensiones > Administrar Extensiones* y buscar "EDA"). Recomendamos este método para que la extensión se mantenga actualizada de manera automática.

Para instalaciones fuera de línea, podemos descargar la última versión del archivo de extensión EDA para importar manualmente en mBlock 3 [aquí](https://raw.githubusercontent.com/DonFaradio/EDA/master/Software/EDA_ext.zip) (botón derecho, Guardar enlace como...).

La extensión está configurada para funcionar tanto en tiempo real como en modo autónomo, y para usar cuatro entradas y salidas fijas, servos convencionales y de rotación continua.

Para armado de sistemas más complejos, se pueden utilizar otros puertos de Arduino en EDA utilizando el mapeo que encontramos [aquí](https://github.com/DonFaradio/EDA/wiki/Hardware) para saber que entradas y salidas utilizar según nuestras necesidades.

## Snap4Arduino

Como plataforma de desarrollo gráfica alternativa, se puede utilizar [Snap4Arduino](http://snap4arduino.rocks/). Algunas de sus características:

* Entorno de desarrollo en bloques, basado en Scratch/Snap/BYOB
* Permite programación en tiempo real
* Soporte para bloques especializados

### Firmata

Para utilizar EDA con el software Snap4Arduino debemos instalar el código de [Firmata](https://github.com/firmata/protocol) en nuestro Arduino Uno, utilizando el [IDE de Arduino](https://github.com/DonFaradio/EDA/wiki/IDEArduino).

En dicha IDE, con nuestra placa Arduino conectada, debemos ir al menú *Archivo>Ejemplos>Firmata>StandardFirmata*.

Una vez cargado ese archivo, debemos subirlo a nuestra placa Arduino Uno usando el botón "Subir"

### Bloques S4A EDA

Recomendamos cargar el archivo de bloques específico disponible [aquí](https://raw.githubusercontent.com/DonFaradio/EDA/master/Software/Bloques%20EDA%20Snap.xml) (botón derecho, Guardar enlace como...) para utilizar S4A con EDA. Estos bloques permiten acceder rápidamente a los puertos de entrada y salida del shield EDA.

## IDE Arduino

El hardware de EDA puede ser utilizado con cualquier entorno de desarrollo compatible con Arduino. 

Para utilizar EDA con la [IDE de Arduino](https://www.arduino.cc/) convencional (o compatibles) simplemente hay que utilizar el mapeo de puertos que encontramos [aquí](https://github.com/DonFaradio/EDA/wiki/Hardware) para saber que entradas y salidas utilizar según nuestras necesidades.

Utilizar la IDE de Arduino nos permite el acceso a infinidad de proyectos variados de software y hardware libre, así como la posibilidad de utilizar una mayor variedad de accesorios y shields.

## Otros lenguajes

Otros entornos compatibles a destacar:

- [ArduinoBlocks](http://www.arduinoblocks.com/)
- [Puredata](https://puredata.info/)
- [Ardublock](http://www.ardublock.com/)

