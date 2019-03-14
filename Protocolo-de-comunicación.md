# Estructura del entramado

La siguiente imagen muestra la trama completa del protocolo de comunicación definido.

<p align="center">
  <img src="https://github.com/adgp97/BOB/blob/master/Wiki/Trama.png">
</p>

<p align="justify">
Como se ve, la trama consta de 4 bytes. Tiene incorporada en el primer byte un bit de start de valor 0 y el primer bit del resto de los bytes es 1, pudiendo ser utilizados para sincronización de data. En la implementación presentada solo se comprueba el bit de inicio de la trama. 
</p>

<p align="justify">
El segundo bit de cada byte tiene el valor del canal digital correspondiente. En la implementación presentada, el osciloscopio solo tiene dos canales digitales cuyos valores se asignan a los primeros dos bytes, asignando 0 a los demás.
</p>

<p align="justify">
La data en binario del canal 0 se reparte entre el primer y segundo byte mientras que la del canal 1 se reparte entre el byte 3 y 4. 
</p>