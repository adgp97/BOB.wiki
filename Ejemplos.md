<p align="justify">
A continuación, se muestran algunos ejemplos donde se pueden observar las señales originales (captura de pantalla de un osciloscopio real) y la señales obtenidas con el osciloscopio realizado.
</p>

* **Señal sinusoidal 2.76Vpp con 1.55VDC @ 100Hz**
<p align="center">
  <img width="333" height="250" src="https://github.com/adgp97/BOB/blob/master/Wiki/Resultados/A100Hz.jpg">
  <img width="333" height="250" src="https://github.com/adgp97/BOB/blob/master/Wiki/Resultados/A100Hz.png">
</p>

<p align="justify">
La señal obtenida es idéntica a la original.
</p>


* **Señal sinusoidal 1.92Vpp con 1.89VDC @ 500Hz**
<p align="center">
  <img width="333" height="250" src="https://github.com/adgp97/BOB/blob/master/Wiki/Resultados/A500Hz.jpg">
  <img width="333" height="250" src="https://github.com/adgp97/BOB/blob/master/Wiki/Resultados/A500Hz.png">
</p>

<p align="justify">
La forma de onda se ve distorsionada ya que solo se toman 5 muestras de cada período de la señal original.
</p>

* **Señal sinusoidal 1.92Vpp con 1.89VDC @ 1KHz**
<p align="center">
  <img width="333" height="250" src="https://github.com/adgp97/BOB/blob/master/Wiki/Resultados/A1KHz.jpg">
  <img width="333" height="250" src="https://github.com/adgp97/BOB/blob/master/Wiki/Resultados/A1KHz.png">
</p>

<p align="justify">
La señal que muestra el osciloscopio realizado es una señal triangular cuya amplitud varía. La apariencia de señal triangular se debe a que solo se toman 2 muestras de la señal original en cada período y a que los puntos se unen con una línea recta (interpolación) al graficar. La variación de la amplitud de la señal se debe a las variaciones de las frecuencias tanto de muestreo como del generador de funciones a partir del cual se generó la señal original, lo que hace que no se pueda muestrear el mismo valor de amplitud en cada período de la señal. En el caso ideal en el que la frecuencia de la señal original fuera 1KHz y que la frecuencia de muestreo fuera 2KHz, la señal que de mostrara en la pantalla del osciloscopio realizado sería una señal triangular cuyos máximos y mínimos fueran constantes.
</p>

* **Señal sinusoidal 1.56pp con 2.04VDC @ 10KHz**

<p align="center">
  <img width="333" height="250" src="https://github.com/adgp97/BOB/blob/master/Wiki/Resultados/A10KHz.jpg">
  <img width="333" height="250" src="https://github.com/adgp97/BOB/blob/master/Wiki/Resultados/A10KHz.png">
</p>

<p align="justify">
En la imagen se puede observar el fenómeno de Aliasing. Si no se supiera la frecuencia de la señal original, de la imagen del osciloscopio realizado se pudiera pensar que la señal original es de una frecuencia menor y que la distorsión de la forma de onda se debería a lo explicado para el caso de 500Hz </p>

* **Señal cuadrada (digital) 3Vpp con 1.47VDC, de forma que se obtenga una señal que varíe entre 0V y 3V, @ 100Hz**

<p align="center">
  <img width="333" height="250" src="https://github.com/adgp97/BOB/blob/master/Wiki/Resultados/D100Hz.jpg">
  <img width="333" height="250" src="https://github.com/adgp97/BOB/blob/master/Wiki/Resultados/D100Hz.png">
</p>
<p align="justify">
Si bien la señal de entrada es analógica, al ser una señal cuadrada de amplitud entre 0V y 3V se puede emular una señal digital periódica. Se observa que la señal digital obtenida es idéntica.
</p>
