# Especificaciones técnicas

## Introducción

EDA tiene como objetivo suministrar al usuario una plataforma didáctica fácil de usar, de bajo costo de fabricación, operación y mantenimiento, y elevada robustez.

## Circuito impreso

El circuito impreso es un diseño de dos capas, fabricado en un proveedor de PCB estándar de la industria. Puede ser solicitado a mayoristas nacionales o extranjeros, y el costo por unidad es inversamente proporcional a la cantidad de unidades a fabricar (el mínimo que realizan los proveedores locales es de 10 unidades).

Completamente ensamblado cumple la función de “shield” de la placa Arduino, y permite agregar un opcional de Puente H para manejar motores de mayor consumo. En caso de no ser necesaria, puede anularse dicha funcionalidad por medio de jumpers.

El circuito tiene cuatro entradas y cuatro salidas del tipo RJ45, con una disposición de contactos detallada en la sección “Conectores” de este documento.

La alimentación de la interfaz se puede realizar a través del conector USB del Arduino (en caso de no utilizar Puente H) o a través del conector Vin del Arduino con una fuente o batería de 9-12Vcc (en caso de utilizar Puente H).

## Conectores