# Circuito del sensor emisor. 

Para el emisor, se requiere un circuito de acondicionamiento compuesto por el integrado MAX232 y sus capacitores de bypass, como se muestra en la figura. 

![](https://github.com/japroyectos-2/Hardware/blob/master/Im%C3%A1genes/Esquem%C3%A1ticos%20de%20los%20circuitos%20implementados/Circuito%20de%20acondicionamiento%20-%20Ultrasonido%20EMISOR.PNG)

En este caso, se conecta en los pines de entrada del MAX232, 10 y 11, las señales de salida del PWM generado por el microcontrolador, se envía la señal negativa a un pin y al otro la negativa,  respectivamente; como se muestra en las siguientes figuras. 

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

Primero, se debe pasar la señal por una etapa de amplificación, en el diseño inicial la etapa de amplificación estaba compuesta por la transición entre dos amplificadores ambos con ganancias de 24; sin embargo, se ajustó el diseño para emplear una sola etapa de ganancia de 16,33, obteniendo el ajuste de la señal mostrado en la siguiente figura, donde el Channel 1 muestra la señal recibida por el sensor receptor y el Channel 2 muestra la señal luego de ser amplificada.

**Eje Norte-Sur**
![](https://github.com/japroyectos-2/Hardware/blob/master/Im%C3%A1genes/Se%C3%B1ales%20obtenidas%20por%20etapas/Ultrasonidos%20Eje%20Norte%20-%20Sur/NS%20-%201.InReceptor%20-%202.AmplificacionReceptor.jpg)
**Eje Este-Oeste**
![](https://github.com/japroyectos-2/Hardware/blob/master/Im%C3%A1genes/Se%C3%B1ales%20obtenidas%20por%20etapas/Ultrasonidos%20Eje%20Este-Oeste/EO%20-%201.InReceptor%20-%202.AmplificacionReceptor.jpg)

FOTOS REV

Channel 1 - Umbral  Channel 2 – Out Amplificador 		Entradas al comparador NS
![](https://github.com/japroyectos-2/Hardware/blob/master/Im%C3%A1genes/Se%C3%B1ales%20obtenidas%20por%20etapas/Ultrasonidos%20Eje%20Norte%20-%20Sur/NS%20-%201.Umbral%20-%202.AmplificacionReceptor.jpg)
Channel 1 - Umbral  Channel 2 – Out Amplificador 		Entradas al comparador NS
![](https://github.com/japroyectos-2/Hardware/blob/master/Im%C3%A1genes/Se%C3%B1ales%20obtenidas%20por%20etapas/Ultrasonidos%20Eje%20Este-Oeste/EO%20-%201.Umbral%20-%202.AmplificacionReceptor.jpg)

Channel 1 – Out MAX232 Channel 2 – Out Comparador 				NS
![](https://github.com/japroyectos-2/Hardware/blob/master/Im%C3%A1genes/Se%C3%B1ales%20obtenidas%20por%20etapas/Ultrasonidos%20Eje%20Norte%20-%20Sur/NS%20-%201.OutMAX232%20-%202.OutComparador.jpg)
Channel 1- Out MAX232 Channel 2 – Out Comparador 					EO
![](https://github.com/japroyectos-2/Hardware/blob/master/Im%C3%A1genes/Se%C3%B1ales%20obtenidas%20por%20etapas/Ultrasonidos%20Eje%20Este-Oeste/EO%20-%201.OutMAX232%20-%202.OutComparador.jpg)
Channel 1 – Out Comparador NS Channel 2 – Out Comparador EO
![](https://github.com/japroyectos-2/Hardware/blob/master/Im%C3%A1genes/Se%C3%B1ales%20obtenidas%20por%20etapas/NS-1.OutCompaparador%20-%20EO-2.OutComparador.jpg)

Channel 1 – Out MAX232 Channel 2  Out Adquisicion 						NS
![](https://github.com/japroyectos-2/Hardware/blob/master/Im%C3%A1genes/Se%C3%B1ales%20obtenidas%20por%20etapas/Ultrasonidos%20Eje%20Norte%20-%20Sur/NS%20-%201.OutMAX232%20-%202.OutAdquisicion.jpg)
Channel 1 – Out MAX232 Channel 2  Out Adquisicion 						EO
![](https://github.com/japroyectos-2/Hardware/blob/master/Im%C3%A1genes/Se%C3%B1ales%20obtenidas%20por%20etapas/Ultrasonidos%20Eje%20Este-Oeste/EO%20-%201.OutMAX232%20-%202.OutAdquisicion.jpg)

Estas mediciones realizadas fueron sin efecto del viento, una vez que se considera este efecto, las señales del emisor y receptor se adelantan  o se retrasan respecto a la dirección en la que el viento interfiere con la transmisión de las señales. 

Direcciones del viento
![](https://github.com/japroyectos-2/Hardware/blob/master/Im%C3%A1genes/Direcciones%20del%20viento.JPG)
Efectos del viento NS
![](https://github.com/japroyectos-2/Hardware/blob/master/Im%C3%A1genes/Se%C3%B1ales%20obtenidas%20por%20etapas/Efectos%20del%20viento%20eje%20Norte%20-%20Sur.JPG)
Efectos del viento EO
![](https://github.com/japroyectos-2/Hardware/blob/master/Im%C3%A1genes/Se%C3%B1ales%20obtenidas%20por%20etapas/Efectos%20del%20viento%20eje%20Este%20-%20Oeste.JPG)

