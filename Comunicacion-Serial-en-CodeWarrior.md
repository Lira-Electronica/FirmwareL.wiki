El proyecto fue elaborado principalmente utilizando el programa CodeWarrior V10.6 en conjunto con la herramienta Processor Expert, sin la necesidad de interfaces extra o interconexiones con software alterno. El lenguaje de programación usado corresponde a Lenguaje C.

En [Código Implementado](https://github.com/Lira-Electronica/FirmwareL/tree/master/Comunicacion_Serial) se encuentra el proyecto con todos los archivos necesarios para su revisión, simulación y replicación. Si bien se pueden hallar diversos archivos correspondientes a la programación de las funciones llamadas, los documentos de interés se encuentran en [Sources](https://github.com/Lira-Electronica/FirmwareL/tree/master/Comunicacion_Serial/Sources), los cuales refieren a los archivos principales y de manejo de excepciones respectivamente.

***

El protocolo de comunicación implementado, se basa en una trama de 9 bytes. El encabezado y los 4 canales

1. 0xFN- Encabezado, para reconocer cuando comienza la comunicación.

1. ![Com Serial Canal 1](https://github.com/Lira-Electronica/FirmwareL/blob/master/Comunicacion%20Serial%20Canal%201.JPG)- Canal 1.

1. ![Com Serial Canal 2](https://github.com/Lira-Electronica/FirmwareL/blob/master/Comunicacion%20Serial%20Canal%202.1.JPG)- Canal 2.

1. ![Com Serial Canal 3](https://github.com/Lira-Electronica/FirmwareL/blob/master/Comunicacion%20Serial%20Canal%203.JPG)- Canal 3.

1. ![Com Serial Canal 4](https://github.com/Lira-Electronica/FirmwareL/blob/master/Comunicacion%20Serial%20Canal%204.JPG)- Canal 4.

Donde,

N: Número de canales a utilizar.

Dx: Sensor Digital. Se utilizaron 3 sensores digitales.

Ax: Sensor Analógico. Se usaron 4 sensores analógicos.
##
##
##
[Regresar a la página anterior](https://github.com/Lira-Electronica/Inicio/wiki)