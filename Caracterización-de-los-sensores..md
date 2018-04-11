# Sensor Ultrasonido.

Para realizar la caracterización de los sensores, se realizó el montaje básico del componente MAX232, como indica el datasheet, sólo con los capacitores de bypass, tomando el pin 10 como entrada (input) y el pin 7 como salida (output), y se realizaron las siguientes conexiones para los sensores: 
* Transmisor: se conectó uno de los pines a la salida del MAX232 (pin7) y el otro pin a tierra. 
* Receptor: se conectó uno de los pines a tierra y el otro se empleó para realizar las mediciones con el osciloscopio. 

De esta forma, se procedió a medir la salida del MAX232 que corresponde a la entrada del sensor transmisor y la salida del sensor receptor par diversas distancias, obteniendo las mediciones mostradas en la siguiente tabla: 

![](https://github.com/japroyectos-2/Hardware/blob/master/Caracterizaci%C3%B3n%20-%20Sensores%20Ultrasonido.JPG)

## Mediciones usando una señal de salida de un generador de funciones.

En este caso, se ajustó el generador de funciones para obtener una señal cuadrada de amplitud de aproximadamente 5V y una frecuencia de aproximadamente 40kHz.

En las siguientes figuras, se muestran las señales obtenidas para una distancia de separación entre los sensores de 10cm y 30cm, respectivamente, para par de sensores correspondientes a cada eje (Norte-Sur y Este-Oeste).

### Eje Norte-Sur.

![](https://github.com/japroyectos-2/Hardware/blob/master/Caracterizaci%C3%B3n%20-%20Ultrasonido%2010cm%20NS%20-%20GF.JPG)
![](https://github.com/japroyectos-2/Hardware/blob/master/Caracterizaci%C3%B3n%20-%20Ultrasonido%2030cm%20NS%20-%20GF.JPG)

### Eje Este-Oeste.

![](https://github.com/japroyectos-2/Hardware/blob/master/Caracterizaci%C3%B3n%20-%20Ultrasonido%2010cm%20EO%20-%20GF.JPG)
![](https://github.com/japroyectos-2/Hardware/blob/master/Caracterizaci%C3%B3n%20-%20Ultrasonido%2030cm%20EO%20-%20GF.JPG)

## Mediciones usando una señal PWM generada por el microcontrolador.

Por otra parte, se generó una señal PWM con el microcontrolador DemoQE128, ajustando el período a 25useg, que es un equivalente a la frecuencia de 40kHz, y cuyo ancho de los puslos corresponde a 12,5useg. 

En las siguientes figuras, se muestran las señales obtenidas para una distancia de separación entre los sensores de 10cm y 30cm, respectivamente, para par de sensores correspondientes a cada eje (Norte-Sur y Este-Oeste).

### Eje Norte-Sur.

![](https://github.com/japroyectos-2/Hardware/blob/master/Caracterizaci%C3%B3n%20-%20Ultrasonido%2010cm%20NS%20-%20DemoQE128.JPG)
![](https://github.com/japroyectos-2/Hardware/blob/master/Caracterizaci%C3%B3n%20-%20Ultrasonido%2030cm%20NS%20-%20DemoQE128.JPG)

### Eje Este-Oeste.

![](https://github.com/japroyectos-2/Hardware/blob/master/Caracterizaci%C3%B3n%20-%20Ultrasonido%2010cm%20EO%20-%20DemoQE128.JPG)
![](https://github.com/japroyectos-2/Hardware/blob/master/Caracterizaci%C3%B3n%20-%20Ultrasonido%2030cm%20EO%20-%20DemoQE128.JPG)

# Sensor Acelerómetro.

