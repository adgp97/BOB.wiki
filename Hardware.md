# Circuito de protección 
Para los canales ***analógicos***, se implementó un circuito te protección como el que se muestra a continuación.

<p align="center">
  <img width="534" height="225" src="https://github.com/adgp97/BOB/blob/master/Wiki/Analogico.PNG">
</p>

<p align="justify">
El circuito consta de un buffer realizado a partir de uno de los 4 op amps del integrado LM324, que se conecta a un diodo Zener de 3 voltios a través de una resistencia de 200 Ω. Además, se utiliza un capacitor electrolítico en la entrada de alimentación del integrado para evitar el rizado. La función del buffer es limitar la corriente que proviene de la señal analógica, mientras que el Zener se encarga de limitar la entrada de voltaje al microcontrolador a 3 voltios. Se implementó un circuito de este tipo para cada canal analógico.
</p>

Para los canales ***digitales***, se implementó un circuito de protección como el que se muestra a continuación.

<p aling="center">
  <img width="582" height="132" src="https://github.com/adgp97/BOB/blob/master/Wiki/Digital.PNG">
</p>

<p align="justify">
El circuito consta de una compuerta NOT obtenida a través del integrado 7404 de 6 compuertas. La necesidad de una compuerta NOT a la entrada del circuito se debe a que el microcontrolador opera con lógica negativa. La salida de la compuerta NOT es de 5 voltios por lo que se emplea un divisor de voltaje antes de ser conectado al diodo Zener a través de la resistencia de 200 Ω. El Zener se encarga de limitar la entrada del microcontrolador a 3 voltios. En la entrada de alimentación del integrado se coloca un capacitor electrolítico para eliminar el rizado. Se implementó un circuito de este tipo para cada uno de los canales digitales.
</p>

Para la ***alimentación*** de los circuitos integrados, se utiliza un circuito regulador como el que se muestra a continuación.

<p align="center">
  <img width="597" height="120" src="https://github.com/adgp97/BOB/blob/master/Wiki/Regulador.PNG"
</p>

<p align="justify">
El circuito consta de un diodo de potencia que se conecta a la fuente y al regulador de 5 voltios, además de capacitores que eliminan el rizado de los voltajes de salida y de entrada. Los capacitores de 10 y 100uF son electrolíticos, el del 100pF es de tántalo.


# Asignación de puertos
La asignación de los puertos de entrada del microcontrolador se lista a continuación.
* Canales analógicos: Ch0 pin PTA0 y Ch1 pin PTA1
* Canales digitales: D0 pin PTA6 y D1 pin PTA7
</p>