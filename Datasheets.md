# Datasheets de los componentes utilizados.

Para este proyecto se empleó una diversa cantidad de componentes, desde componentes pasivos, amplificadores operacionales, inversores, reguladores de voltaje, hasta los sensores requeridos para el funcionamiento del Anemómetro y del Detector de Sismos, de los que se deben considerar ciertas características o especificaciones para el diseño circuital de proyecto y así asegurar el buen funcionamiento con un margen de seguridad para los componentes. 

Se estudiaron los datasheets correspondientes, y se tomaron en consideración algunas características, que se listan a continuación. 

## Sensor para el Detector de sismos: MMA1260D-Low G-Z Axis.

Este sensor es un acelerómetro capacitivo de silicona y micromecanizado para el acondicionamiento de la señal, con las siguientes características consideradas: 

* Powered acceleration: gpd=1500g. 
* Unpowered acceleration: gupd=2000g. 
* Supply Voltage VDD: -0,3V to 7,0V.
* **Operating Range:**
* Supply Voltage VDD: Minimum=4,75V, Typical=5V, Maximum=5,25V.
* Supply Current IDD: Minimum=1,1mA, Typical=2,2mA, Maximum=3,2mA.
* Acceleration Range: gfs=1,5g (typical).
* **Output Signal:**
* Zero G, Voff: Minimum=2,25V, Typical=2,5V, Maximum=2,75V. 
* Sensitivity S: Minimum=1140mv/g, Typical=1200mV/g, Maximum=1260mV/g.
* Bandwidth Response f(-3dB): Minimum=40Hz, Typical=50Hz, Maximum=60Hz.
* Nonlinearity NLout: Minimum=-1,0% FSO, Maximum=+1,0% FSO.
* **Mechanical Characteristics:**
* Transverse Sensivity Vxz,yz: Maximum=5,0% FSO.

![MMA1260](https://github.com/japroyectos-2/Hardware/blob/master/Im%C3%A1genes/Datasheets/MMA1260D.JPG)

![](https://github.com/japroyectos-2/Hardware/blob/master/Im%C3%A1genes/Datasheets/Aceler%C3%B3metro.jpg)

En el siguiente [enlace](https://people.ece.cornell.edu/land/courses/ece4760/FinalProjects/s2008/jvk7_yy244/jvk7_yy244/MMA1260D.pdf) se puede estudiar el datasheet con todas las características de este componente. 

## Sensor para el Anemómetro: SRF04. 

En este caso, se empleó sólo el sensor sin el circuito integrado correspondiente al acondicionamiento y la adquisición de la señal, por lo que se procedió a implementar el esquemático correspondiente al datasheet del componente; sin embargo, hubo que hacer diversos cambios para ajustar ciertos parámetros que se muestran en la sección de acondicionamiento y adquisición de esta señal. 

En el siguiente [enlace](http://inside.mines.edu/~whoff/courses/EENG383/lab/SRF04%20Technical%20Documentation.pdf) se puede observar el esquemático inicial para el diseño de los circuitos de acondicionamiento y adquisición. 

### Componente LM324-4: amplificador operacional. 

Este es un circuito integrado que posee cuatro amplificadores operacionales independientes de alta ganancia que puede alimentarse de las dos formas posibles: Single Supply o Dual Supply, según los requerimientos del diseño. kas características tomadas en consideración fueron: 

* Large DC Voltage Gain: 100 dB.
* Wide Bandwidth (Unity Gain): 1 MHz. 
* Single Supply: 3V to 32V. 
* Dual Supply: (+/-)1,5V to (+/-)16V. 
* Input Offset Voltage (Ta=25°C): Typical=2mV, Maximum=3mV.
* Input Bias Current: Typical=45nA, Maximum=100nA.
* Input Offset Current: Typical=5nA, Maximum=30nA.
* Input Common-Mode Voltage Range: Maximum=(V+)-1,5V.

![LM324-4](https://github.com/japroyectos-2/Hardware/blob/master/Im%C3%A1genes/Datasheets/LM324-4.jpg)

En el siguiente [enlace](http://www.ti.com/lit/ds/symlink/lm124-n.pdf) se encuentra el datasheet con todas las características correspondientes al componente. 

### Componente SN7404-6: Circuito integrado de inversores.

Este circuito integrado consta de  seis (6) inversores integrados, se consideró las características del componente para la alimentación de 5V, que es la aportada por el regulador de voltaje.

* Single Supply Voltage Vcc: Minimum=4,75V, Typical=5V, Maximum=5,25V.
* High-Level Input Voltage Vih: Minimum=2V.
* Low-Level Input Voltage Vil: Maximum=0,8V.
* High-Level Output Current Ioh: Maximum=-0,4mA.
* Low-Level Output Current Iol: Maximum=8mA. 

![SN7404-6](https://github.com/japroyectos-2/Hardware/blob/master/Im%C3%A1genes/Datasheets/SN7404-6.jpg)

En el siguiente [enlace](https://www.ti.com/lit/ds/symlink/sn74ls04.pdf) se encuentra el datasheet correspondiente a dicho inversor integrado. 

### Componente LM2940-5: Regulador de voltaje. 

Este componente es un circuito integrado con función de regulador de voltaje positivo, suministrando una caída de 5V a una corriente de 1A, que incluye un circuito de reducción de corriente inactivo, del cuál se tomaron las siguientes consideraciones: 

* Input Voltage Range: 6V to 26V.
* Dropout Voltage Typical 0,5V at Iotu=1A. 
* Output Voltage: Minimum=4,75V, Typical=5V, Maximum=5,25V. 
* Line Regulation: Typical=20mV, Maximum=50mV.
* Load Regulation: Typical=35mV, Maximum=80mV.
* Output Impedance: Typical=35mOhms.
* Quiescent Current: Typical=10mA, Maximum=20mA. 

![LM2940-5](https://github.com/japroyectos-2/Hardware/blob/master/Im%C3%A1genes/Datasheets/LM2940%20-%205.jpg)

En el siguiente [enlace](http://www.ti.com/lit/ds/symlink/lm2940c.pdf) se encuentra disponible el datasheet de este componente. 

### Componente LM311: Comparador de voltaje. 

Este componente es un comparador de voltaje de alta velocidad, compatible con circuitos de tipo TTL y MOS, así como permite un amplio rango de voltajes para la alimentación del integrado de modo Single Supply o Dual Supply, para amplificadores operacionales se puede alimentar con (+/-)15V y para sistemas lógicos se puede alimentar con 5V. Las características consideradas fueron: 

* Supply Voltage: (+/-)18V. 
* Differential Input Voltage: Maximum=(+/-)30V.
* Input Voltage: (+/-)15V.
* Input Offset Voltage: Typical=2mV, Maximum=7,5mV.
* Input Offset Current: Typical=6nA, Maximum=50nA.
* Input Bias Current: Typical=100nA, Maximum=250nA.

![LM311](https://github.com/japroyectos-2/Hardware/blob/master/Im%C3%A1genes/Datasheets/LM311.jpg)

En el siguiente [enlace](http://www.ti.com/lit/ds/symlink/lm211.pdf) se pueden estudiar las demás especificaciones de este componente. 

### Componente MAX232: Controlador-Receptor dual. 

Este circuito integrado es un controlador-receptor dual con un generador de voltaje capacitivo que permite suministrar los niveles de voltaje TIA/EIA-232-F a partir de un único suministro de 5V. Asimismo, cada receptor convierte las entradas TIA/EIA-232-F en niveles de 5V TTL/CMOS, mientras que cada controlador convierte los niveles de entrada TTL/CMOS en niveles TIA/EIA-232-F.

* Typical Threshold: 1,3V.
* Typical Hysteresis: 0,5V.
* Input leves: (+/-)30V.
* Supply Voltage Vcc: Minimum=4,5V, Typical=5V, Maximum=5,5V.
* High-Level Input Voltage: Minimum=2V.
* Low-Level Input Voltage: Maximum=0,8V.

![MAX232](https://github.com/japroyectos-2/Hardware/blob/master/Im%C3%A1genes/Datasheets/MAX232.png)

En el siguiente [enlace](http://www.ti.com/lit/ds/symlink/max232.pdf) se encuentra disponible el datasheet de este componente. 