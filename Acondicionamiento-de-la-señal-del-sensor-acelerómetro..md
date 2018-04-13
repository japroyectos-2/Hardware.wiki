# Circuito de acondicionamiento. 

Una vez caracterizada la señal de salida del sensor acelerómetro de un sólo eje, se procedió a diseñar el circuito de acondicionamiento de la señal para poder procesarla a través del microcontrolador. Este diseño consta de dos etapas: 

1. **Tierra virtual.** 

La alimentación del OpAmp para la etapa de amplificación era de 5V, y debido al nivel DC de 3,4V de las señal del sensor en caso estático, se colocó una tierra virtual que permite agregar un voltaje (en este caso de 3,4V aproximadamente) que funciona como tierra del resto del circuito y que se encuentra entre los parámetros de la alimentación de la siguiente etapa.

2. **Amplificación.**

En esta etapa, se busca amplificar la señal para que sea más sencillo detectar los cambios debido al movimiento del sensor en el eje de rotación por el microcontrolador y poder generar las alertas de sismos. 

![](https://github.com/japroyectos-2/Hardware/blob/master/Im%C3%A1genes/Esquem%C3%A1ticos%20de%20los%20circuitos%20implementados/Circuito%20de%20acondicionamiento%20-%20Acelerometro.jpeg)

En la siguiente figura, se muestra el montaje experimental de los circuitos de acondicionamiento y adquisición empleados para el sensor acelerómetro. En este caso, se empleó el circuito de adquisición analógico, y se conectó al mismo componente LM324 empleado para el amplificador. 

![](https://github.com/japroyectos-2/Hardware/blob/master/Im%C3%A1genes/Esquem%C3%A1ticos%20de%20los%20circuitos%20implementados/Montaje%20del%20Circuito%20de%20Acondicionamiento%20y%20Adquisici%C3%B3n%20del%20Aceler%C3%B3metro.JPG)

Para observar los cambios de la señal al ser trasnmitida por el canal de acondicionamiento y de adquisición, se muestran las siguientes figuras: 

En este caso, se observa en el Channel 1 del osciloscopio la señal de salida del sensor acelerómetro, mientras que en el Channel 2 se observa la señal luego de la etapa de amplificación, y los efectos que se produce en la señal luego de detectar pertubaciones en el eje de rotación Z.

![](https://github.com/japroyectos-2/Hardware/blob/master/Im%C3%A1genes/Se%C3%B1ales%20obtenidas%20por%20etapas/Aceler%C3%B3metro/Acelerometro%20-%201.SalidaSensor%20-%202.Amplificacion.jpg)

Finalmente, se observa en el Channel 1 la señal luego de pasar por el canal de acondicionamiento de la señal, mientras que en el Channel 2, se muestra la señal luego de pasar por el canal de adquisición analógico, junto que el efecto que produce sobre la señal alguna pertubación en el eje de rotación Z.  

![](https://github.com/japroyectos-2/Hardware/blob/master/Im%C3%A1genes/Se%C3%B1ales%20obtenidas%20por%20etapas/Aceler%C3%B3metro/Acelerometro%20-%201.Amplificacion%20-%202.Adquisicion.jpg)