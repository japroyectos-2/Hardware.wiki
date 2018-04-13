# Circuito del sensor emisor. 

Para el emisor, se requiere un circuito de acondicionamiento compuesto por el integrado MAX232 y sus capacitores de bypass, como se muestra en la figura. 

![](https://github.com/japroyectos-2/Hardware/blob/master/Im%C3%A1genes/Esquem%C3%A1ticos%20de%20los%20circuitos%20implementados/Circuito%20de%20acondicionamiento%20-%20Ultrasonido%20EMISOR.PNG)

En la siguiente figura, se muestra el montaje experimental realizado.

![](https://github.com/japroyectos-2/Hardware/blob/master/Im%C3%A1genes/Esquem%C3%A1ticos%20de%20los%20circuitos%20implementados/Montaje%20Circuito%20de%20Acondicionamiento%20del%20Ultrasonido%20Emisor.JPG)

En este caso, se conecta en los pines de entrada del MAX232, 10 y 11, las señales de salida del PWM generado por el microcontrolador, se envía la señal negativa a un pin y al otro la positiva,  respectivamente; como se muestra en las siguientes figuras. 

![](https://github.com/japroyectos-2/Hardware/blob/master/Im%C3%A1genes/Se%C3%B1ales%20obtenidas%20por%20etapas/Ultrasonidos%20Eje%20Este-Oeste/EO%20-%20PWM%20(Demo)%20-%201.High%20-%202.Low.jpg)

Luego, la señal es procesada por el integrado, que con las dos señales de entrada cuadrada a la salida genera una señal cuadrada con aumento en amplitud que es enviada directamente a los pines del sensor ultrasonido, dicha señal varía en un rango de 10V a -10V, como se muestra en las siguientes figuras. 

**Eje Norte-Sur:**
![](https://github.com/japroyectos-2/Hardware/blob/master/Im%C3%A1genes/Se%C3%B1ales%20obtenidas%20por%20etapas/Ultrasonidos%20Eje%20Norte%20-%20Sur/NS%20-%20MAX232%20-%201.High%20-%202.Low.jpg)
**Eje Este-Oeste:**
![](https://github.com/japroyectos-2/Hardware/blob/master/Im%C3%A1genes/Se%C3%B1ales%20obtenidas%20por%20etapas/Ultrasonidos%20Eje%20Este-Oeste/EO%20-%20MAX232%20-%201.High%20-%202.Low.jpg)

En la siguiente imagen, se muestra la comparación entre las dos señales de salida del MAX232, la que corresponde al emisor Norte (Channel 1) y la que corresponde al emisor Sur (Channel 2).

![](https://github.com/japroyectos-2/Hardware/blob/master/Im%C3%A1genes/Se%C3%B1ales%20obtenidas%20por%20etapas/NS-1.OutMAX232%20-%20EO-2.OutMAX232.ch2.jpg)

# Circuito del sensor receptor. 

Para el receptor, se tiene que la señal recibida en un principio es similar a la mostrada en la caracterización del sensor, es por ello que se intentó reproducir el montaje del esquemático de los canales de acondicionamiento y adquisición mostrados en el datasheet del sensor; sin embargo, hubo que realizar diversos ajustes a las etapas, mostrando el diseño final en la siguiente figura. 

![](https://github.com/japroyectos-2/Hardware/blob/master/Im%C3%A1genes/Esquem%C3%A1ticos%20de%20los%20circuitos%20implementados/Circuito%20de%20acondicionamiento%20-%20Ultrasonido%20RECEPTOR.png)

Cuyo montaje experimental corresponde a la siguiente figura.

![](https://github.com/japroyectos-2/Hardware/blob/master/Im%C3%A1genes/Esquem%C3%A1ticos%20de%20los%20circuitos%20implementados/Montaje%20Circuito%20de%20Acondicionamiento%20del%20Ultrasonido%20Receptor.JPG)

Primero, se debe pasar la señal por una etapa de amplificación, en el diseño inicial la etapa de amplificación estaba compuesta por la transición entre dos amplificadores ambos con ganancias de 24; sin embargo, se ajustó el diseño para emplear una sola etapa de ganancia de 16,33, obteniendo el ajuste de la señal mostrado en la siguiente figura, donde el Channel 1 muestra la señal recibida por el sensor receptor y el Channel 2 muestra la señal luego de ser amplificada.

**Eje Norte-Sur**
![](https://github.com/japroyectos-2/Hardware/blob/master/Im%C3%A1genes/Se%C3%B1ales%20obtenidas%20por%20etapas/Ultrasonidos%20Eje%20Norte%20-%20Sur/NS%20-%201.InReceptor%20-%202.AmplificacionReceptor.jpg)
**Eje Este-Oeste**
![](https://github.com/japroyectos-2/Hardware/blob/master/Im%C3%A1genes/Se%C3%B1ales%20obtenidas%20por%20etapas/Ultrasonidos%20Eje%20Este-Oeste/EO%20-%201.InReceptor%20-%202.AmplificacionReceptor.jpg)

Luego, debe enviarse la señal a un comparador de nivel alimentado con Dual Supply, los 5V de la alimentación de todo el sistema y los -10V que se obtienen en una de las configuraciones del pin de salida 6 del MAX232 para el acondicionamiento de los emisores. En este caso, la entradas al comparador corresponden a la salida de la etapa de amplificación de la señal recibida y a un umbral de nivel DC ajustado con la configuración del potenciómetro, que permite eliminar todas aquellas señales que recibe el receptor que sean menores a ese umbral, eliminando el ruido. En el esquématico del fabricante, este umbral estaba diseñado con la conexión en serie de una resistencia y un diodo desde una de las salidas del MAX232 hasta la entrada al comparador, pero para mejorar la calidad de la señal y reducir los efectos de distorsión por ruido, se cambió el diseño.

En la siguiente figura, se muestran ambas entradas al comparador: en el Channel 1 del osciloscopio, el umbral calibrado con el potenciómetro; y en el  Channel 2, la salida de la etapa de amplificación.

**Eje Norte-Sur**
![](https://github.com/japroyectos-2/Hardware/blob/master/Im%C3%A1genes/Se%C3%B1ales%20obtenidas%20por%20etapas/Ultrasonidos%20Eje%20Norte%20-%20Sur/NS%20-%201.Umbral%20-%202.AmplificacionReceptor.jpg)

**Eje Este-Oeste**
![](https://github.com/japroyectos-2/Hardware/blob/master/Im%C3%A1genes/Se%C3%B1ales%20obtenidas%20por%20etapas/Ultrasonidos%20Eje%20Este-Oeste/EO%20-%201.Umbral%20-%202.AmplificacionReceptor.jpg)

En la siguiente figura, se muestra la señal de salida del sensor emisor en el Channel, y la señal de salida del comparador en el Channel 2.

**Eje Norte-Sur**
![](https://github.com/japroyectos-2/Hardware/blob/master/Im%C3%A1genes/Se%C3%B1ales%20obtenidas%20por%20etapas/Ultrasonidos%20Eje%20Norte%20-%20Sur/NS%20-%201.OutMAX232%20-%202.OutComparador.jpg)
**Eje Este-Oeste**
![](https://github.com/japroyectos-2/Hardware/blob/master/Im%C3%A1genes/Se%C3%B1ales%20obtenidas%20por%20etapas/Ultrasonidos%20Eje%20Este-Oeste/EO%20-%201.OutMAX232%20-%202.OutComparador.jpg)

A continuación, se muestran ambas señales recibidas por los sensores receptores luego de pasar por el canal de acondicionamiento; el Channel 1 corresponde al eje Norte-Sur y el Channel 2 corresponde al eje Este-Oeste.

![](https://github.com/japroyectos-2/Hardware/blob/master/Im%C3%A1genes/Se%C3%B1ales%20obtenidas%20por%20etapas/NS-1.OutCompaparador%20-%20EO-2.OutComparador.jpg)

Finalmente, las señales de los sensores receptores se deben pasar por el canal de adquisición para ser enviados al microcontrolador DemoQE128, en este caso, como las salidas del canal de adquisición obtenidas poseían una polaridad negativa, fueron enviadas a las entradas del canal de adquisición digital para invertir las polaridades. En la siguiente figura, se muestra en el Channel 1 la señal de salida del sensor emisor y en el Channel 2 la señal de salida del canal de adquisición digital del sensor receptor.

**Eje Norte-Sur**
![](https://github.com/japroyectos-2/Hardware/blob/master/Im%C3%A1genes/Se%C3%B1ales%20obtenidas%20por%20etapas/Ultrasonidos%20Eje%20Norte%20-%20Sur/NS%20-%201.OutMAX232%20-%202.OutAdquisicion.jpg)
**Eje Este-Oeste**
![](https://github.com/japroyectos-2/Hardware/blob/master/Im%C3%A1genes/Se%C3%B1ales%20obtenidas%20por%20etapas/Ultrasonidos%20Eje%20Este-Oeste/EO%20-%201.OutMAX232%20-%202.OutAdquisicion.jpg)


Estas mediciones realizadas fueron sin efecto del viento, una vez que se considera este efecto, las señales del emisor y receptor se adelantan o se retrasan respecto a la dirección en la que el viento interfiere con la transmisión de las señales, en la siguiente figura se muestra un diagrama con los efectos que produce el viento sobre la transmisión de la señal respecto a los sensores emisores.

![](https://github.com/japroyectos-2/Hardware/blob/master/Im%C3%A1genes/Direcciones%20del%20viento.JPG)

Para el caso del eje Norte-Sur, se tiene que el sensor emisor corresponde al Norte, por lo que al incidir el viento con dirección Sur, la señal emitida por el sensor va a tardar menos tiempo en llegar al sensor receptor ubicado en la posición sur, es por ello que se observa en la imagen que la señal recibida llega despalazada hacia la izquierda, es decir, presenta un adelanto temporal. Mientras que si el viento incide en dirección Norte, la señal emitida por el sensor tardaría mas tiempo en llegar al sensor receptor, por lo que la señal presenta un retraso temporal, como se muestra en la imagen.

![](https://github.com/japroyectos-2/Hardware/blob/master/Im%C3%A1genes/Se%C3%B1ales%20obtenidas%20por%20etapas/Efectos%20del%20viento%20eje%20Norte%20-%20Sur.JPG)

Para el caso del eje Este-Oeste, el sensor emisor es el correspondiente al Este, y se presenta el mismo fenómeno que para el caso del eje contrario; es decir, si el viento incide en la misma dirección del sensor emisor, la señal presenta un adelanto temporal, mientras que si incide en dirección contraria al sensor emisor, la señal presenta un retraso temporal. 

![](https://github.com/japroyectos-2/Hardware/blob/master/Im%C3%A1genes/Se%C3%B1ales%20obtenidas%20por%20etapas/Efectos%20del%20viento%20eje%20Este%20-%20Oeste.JPG)