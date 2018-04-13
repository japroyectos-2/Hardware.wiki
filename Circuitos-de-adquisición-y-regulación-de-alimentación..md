# Regulación de alimentación del sistema. 

Este circuito permite regular el voltaje positivo que suministra la fuente de poder, de modo que como la fuente de poder nunca suministra 5V exactamente, a partir de 6,5V que sean suministrados desde la fuente de poder, este circuito genera una salida de un voltaje DC de 5V. Esto se hace a fin de evitar que se alimenten todos los circuitos con más de 5V generando saturaciones en las señales o que los voltajes de las señales exceda el rango permitido para la lectura con el microcontrolador. 

![](https://github.com/japroyectos-2/Hardware/blob/master/Im%C3%A1genes/Esquem%C3%A1ticos%20de%20los%20circuitos%20implementados/Regulador%20%20para%20la%20alimentaci%C3%B3n.jpeg)

# Adquisición de señales analógicas. 

Este diseño circuital consta de la implementación de un amplificador operacional como un seguidor de voltaje a fin de mantener el mismo voltaje de la entrada positiva, mientras que este sea menor o igual a 5V, si el voltaje se excede de dicho valor el amplificador lo satura, para proteger al DemoQE128. En caso de que la salida del OpAmp sea de 5V, se debe colocar un circuito de un divisor de voltaje de 5V a 3V, para que la señal recibida por el DemoQE128 no sea mayor a 3V.

El circuito estaba diseñado para implementar un diodo Zener de 3,0V, para que funcionara como protección para el DemoQE128, evitando que reciba señales con voltajes mayores a 3,0V; sin emabargo, este generaba una distorsión en la señal, por lo que se decidió quitarlo. 

![](https://github.com/japroyectos-2/Hardware/blob/master/Im%C3%A1genes/Esquem%C3%A1ticos%20de%20los%20circuitos%20implementados/Circuitos%20de%20adquisici%C3%B3n%20-%20Anal%C3%B3gico.jpeg)

# Adquisición de señales digitales. 

Este circuito, consta de la implementación de inversores, que sirven para invertir la polaridad de la señal recibida en la entrada, así mismo posee un divisor de voltaje de 5V a 3V para la protección del DemoQE128. 

Este circuito, también constaba de un diseño con un diodo Zener de 3,0V a la salida, pero por la distorsión que causaba en la señal, se decidió quitarlo de la implementación.

![](https://github.com/japroyectos-2/Hardware/blob/master/Im%C3%A1genes/Esquem%C3%A1ticos%20de%20los%20circuitos%20implementados/Circuito%20de%20adquisici%C3%B3n%20-%20Digital.jpeg)