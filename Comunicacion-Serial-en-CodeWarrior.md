El proyecto fue elaborado principalmente utilizando el programa CodeWarrior V10.6 en conjunto con la herramienta Processor Expert, sin la necesidad de interfaces extra o interconexiones con software alterno. El lenguaje de programación usado corresponde a Lenguaje C.

En [Código Implementado](https://github.com/Lira-Electronica/FirmwareL/tree/master/Comunicacion_Serial) se encuentra el proyecto con todos los archivos necesarios para su revisión, simulación y replicación. Si bien se pueden hallar diversos archivos correspondientes a la programación de las funciones llamadas, los documentos de interés se encuentran en [Sources](https://github.com/Lira-Electronica/FirmwareL/tree/master/Comunicacion_Serial/Sources), los cuales refieren a los archivos principales y de manejo de excepciones respectivamente.

## **Protocolo de comunicación**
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

Inicialmente, se realizó un shift a la derecha de 4 bits, ese valor obtenido se asigna a una posición A. Luego se tomaron los 8 bits menos significativos y se guardaron en C. A partir del valor de A, se desplazó 7 bits a la derecha para obtener los 8 bits restantes y se almacenaron en B, se tomaron los 8 bits menos significativos de B y se guardaron en B, reescribiendo este valor. Si se activa un sensor digital se guarda un 1 en la posición _'B **or** 0x40'_ o _'B **or** 0x20'_, y si no, se deja el valor como estaba.


``` C
// PROTOCOLO DE COMUNICACION PARA LOS SENSORES//
//Ejemplo Canal 1
	    		iADC.u16=iADC.u16>>4;
	    		A1 = iADC.u16;
	    		C1 = A1 & 0x7F; //Tomo los 8 bits menos significativos 
	    		B1 = A1>>7;	//Desplazamos 7 bits a la derecha para obtener los 8 bits restantes
	    		B1 = B1 & 0x1F; //Tomamos los 8 bits menos significativos de B y lo guardamos en B
	    		if(H1==0){B1= B1|0x40;
	    		}else{B1=B1;}
	    		if(H2==0){B1=B1|0x20;}
	    		else{B1=B1;}
```


Luego esos 9 bytes obtenidos se guardan en un arreglo y así se obtienen las 9 tramas de la comunicación serial.

```C
//Concatenamos el arreglo
	    		Array[0] = 0xFF;
	    		Array[1] = B1;
	    		Array[2] = C1;
	    		Array[3] = B2;
	    		Array[4] = C2;
	    		Array[5] = B3;
	    		Array[6] = C3;
	    		Array[7] = B4;
                        Array[8] = C4;
```

##
##
##
[Regresar a la página anterior](https://github.com/Lira-Electronica/Inicio/wiki)