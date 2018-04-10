# Estación Meteorológica.

Este proyecto tiene como objetivo diseñar un prototipo que realice mediciones de algunos factores meteorológicos: la velocidad y dirección del viento, la temperatura ambiental, y la detección de ondas sísmicas; para ello, se desarrollará un prototipo compuesto por un anemómetro ultrasónico y un detector de sismos, sin el uso de partes móviles con el fin de ofrecer un equipo más económico y que requiera de un mantenimiento más sencillo y menos frecuente.

La implementación del anemómetro está basada en el uso de sensores ultrasónicos que permitan medir la temperatura ambiental, la velocidad y la dirección del viento, por medio de un procesamiento digital de la señal. Por otra parte, el detector de ondas sísmicas se implementa mediante el uso de un sensor acelerómetro que permite registrar actividades físicas de la superficie en la que se encuentra, y así detectar los movimientos de la corteza terrestre y medir su aceleración. 

El hardware del prototipo consta de los siguientes bloques: el sistema de monitoreo (mediciones que realizan los sensores), el sistema de acondicionamiento y adquisición de la señal, y sistema de control (procesamiento de la señal y cálculos matemáticos). A su vez, se cuenta con un software, cuyo diseño se basa en la transmisión de datos por medio de comunicación serial entre la tarjeta programable y una computadora, que permita presentar los datos, así como la configuración del prototipo y la descarga de los mismos, para un análisis de las condiciones climáticas, basadas en la comparación de las mediciones obtenidas y los rangos normales de dichas condiciones para poder generar estados de alerta. 

_Los parámetros medidos se presentan de forma analógica y digital, son procesados por el sistema de control, que consta de tarjeta programable DEMOQE128, donde se realizan los cálculos de la temperatura, velocidad y dirección. Luego, por medio de la comunicación serial, que permite realizar el monitoreo, la presentación de datos. El monitoreo permite verificar el funcionamiento del sensor en tiempo real. La presentación de datos, permite mostrar los resultados de las mediciones y del procesamiento de la señal, a fin de propiciar un análisis meteorológico que cumpla con las funciones básicas para la detección de ciertas condiciones de alerta climáticas._

_Asimismo, el prototipo del hardware consta de un diseño sin partes móviles, es decir, sin el uso de sensores móviles o motores, que permita realizar las funciones de un anemómetro mecánico evitando los daños producidos en el equipo por el desgaste progresivo que genera el movimiento y el efecto de los factores ambientales sobre el funcionamiento de los ejes de movilidad de los sensores; a fin de proporcionar un sistema de medición de bajo costo y que no requiera mantenimiento continuo._

# Descripción del sistema.

	El diseño mecánico del prototipo consta de la implementación de diversos sensores analógicos y digitales, fijados en un mismo esquema físico pero realizando mediciones de forma independiente del resto. 
	Para el caso del sistema de medición de la temperatura ambiental, la velocidad y la dirección del viento, se utiliza un sistema con cuatro sensores ultrasónicos (de tipo digital) orientados en dos ejes: Norte-Sur y Este-Oeste. La onda de ultrasonido es una onda acústica de frecuencia imperceptibles por el oído humano, que poseen una dirección de propagación longitudinal, permitiendo emplear las mediciones en función de la propagación de la misma entre un transmisor y un receptor. 
	Considerando los parámetros:  
	d: distancia entre los dos sensores ultrasónicos ubicados en el mismo eje (debe ser igual para cada eje) [m]
	t1 y t2: tiempos de tránsito que tarda la señal de ir de un sensor a otro en el mismo eje [s]
	VN-S y VE-O: velocidad del viento paralela a cada eje [m/s]
	T: temperatura del ambiente [K]
	c: velocidad del sonido [m/s]
	V: velocidad del viento considerando las componentes de cada eje [m/s]
	Θ: ángulo de la dirección del viento [°]

De modo que, el tiempo de vuelo o de tránsito entre los sensores con viento es relativo, considerando para una dirección y su dirección contraria para cada eje, es decir, se mide para las cuatro direcciones posibles, teniendo que: 
t1ns=  d/(c + Vns)                 t2ns=  d/(c - Vns)
t1eo=  d/(c + Veo)                t2eo=  d/(c - Veo)           (1)
	Así, la velocidad del viento paralela a cada eje está dada por: 
Vns=  d/2∙(1/t1ns  - 1/t2ns)              Veo=  d/2∙(1/t1eo  - 1/t2eo)            (2)
	De las cuatro ecuaciones anteriores, se puede reescribir la velocidad del sonido como: 
cns=  (d (t1ns-t2ns))/(2 ∙ t1ns ∙ t2ns)                   ceo=  (d (t1eo-t2eo))/(2 ∙ t1eo ∙ t2eo)     (3)
	Por otra parte, la velocidad del sonido y la temperatura del medio tienen la siguiente relación: 
c=20∙ √T          (4)

Luego, de las ecuaciones (3) y (4), se obtiene la expresión de temperatura para cada eje: 
Tns= ((d∙(t1ns+t2ns))/(40 ∙t1ns ∙t2ns))^2        Teo= ((d∙(t1eo+t2eo))/(40 ∙t1eo ∙t2eo))^2      (5)
De las expresiones (3), las velocidades en cada eje permiten realizar una suma vectorial para determinar la dirección y velocidad total del viento, quedando: 
V=  √(〖Vns〗^2+〖Veo〗^2 )       (6)
	A su vez, la temperatura se obtiene mediante el promedio de las temperaturas de cada eje: 
T=  (Tns+Teo)/2       (7)
	Finalmente, la dirección del viento se determina mediante:
θ=  tan^(-1)⁡(Vns/Veo)        (8)
	

	Para el caso de la detección de ondas sísmicas, se usará un acelerómetro analógico, situado en la base del anemómetro ultrasónico que debe estar fijado rígidamente para evitar errores en las mediciones. El acelerómetro actuará como sismógrafo permitiendo la detección de sismos, la intensidad y duración de estos. Asimismo, se definirán ciertas condiciones de dichos parámetros para definir las altas intensidades y generar una señal de alarma. 
	Este acelerómetro tiene como salida tres voltajes, que representan los ejes de rotación (x, y, z) del acelerómetro cuando es agitado, estos voltajes se pueden relacionar con la posición y así, por medio de las ecuaciones de movimiento pueden lograrse las mediciones que se desean para el detector de ondas sísmicas deseado. 
	Siendo las ecuaciones de movimiento mostradas a continuación:
 

Asimismo, cada señal recibida por los sensores pasará por una etapa de adquisición y acondicionamiento, que luego serán digitalizadas y programadas desde la PC gracias al sistema de desarrollo de bajo costo de microcontroladores freescale DEMOQE128, que utiliza un entorno de desarrollo integrado (IDE) llamado “CodeWarrior” en su modo “Processor Expert”, para obtener las mediciones realizadas por los sensores. 

Las mediciones serán enviadas por medio de comunicación serial a una aplicación en la PC, diseñada en el lenguaje de "Processing", para observar de manera gráfica lo obtenido en un principio por los sensores aplicados que conforman la estación meteorológica. En principio, esta aplicación  contará con:
* Brújula, que indicará la dirección del viento.
* Indicador de la velocidad del viento.
* Termómetro, que indicará la temperatura.
* Sismógrafo, donde se presentarán las variaciones de la intensidad sísmica. 
* Leds de alarmas, para cuando exista algún sismo de alta intensidad y vientos de grandes velocidades.
