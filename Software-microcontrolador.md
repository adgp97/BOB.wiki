<p align="justify">
Para la creación y sintetización del proyecto, se utiliza CodeWarrior Development Studio V10.6 junto con la herramienta Processor Expert. 
</p>

<p align="justify">
Al comienzo del proyecto se seleccionó el microcontrolador MC9S08QE128 y se configuró la frecuencia del reloj del bus interno a 7.4 MHz.
</p>

<p align="justify">
Se utilizaron los siguientes componentes de la librería de Processor Expert:
</p>


<li align="justify"><b>ADC</b>: conversor analógico/digital.</li>
Canal analógico 0 y 1 a los puertos PTA0 y PTA1, respectivamente; resolución de 12 bits y tiempo de conversión 5.75 us.
<li align="justify"><b>AsynchroSerial</b>: comunicación serial asíncrona. Ancho del buffer de salida de 8 bytes, tasa de baudios 115200.</li>
<li align="justify"><b>BitIO</b>: entrada/salida de un bit. Puertos PTA6 y PTA7 configurados como entrada y asignados a los canales digitales D0 y D1, puerto PTC0 configurado como salida (LED parpadeante). El microcontrolador opera con lógica negativa.</li>
<li align="justify"><b>TimerInt</b>: interrupción periódica. Período de interrupción de 0.5 ms.</li>

<p align="justify">
La siguiente imagen muestra el diagrama de flujo del programa.
</p>

<p align="center">
  <img width="255" height="667" src="https://github.com/adgp97/BOB/blob/master/Wiki/Programa_principal.png">
</p>

<p align="justify">
Para cumplir con el objetivo de ancho de banda de 1 KHz, se introduce una interrupción por tiempo cada 0.5 ms (1 / 2*fmax, según el teorema de Nyquist) que le asigna el valor de 1 a una bandera. El valor de esta bandera se verifica antes de ejecutar el código principal, de manera que el muestreo y conversión de la data, entramado y envío por puerto serial solo se ejecute cuando la bandera tenga el valor de 1. Luego de la ejecución de código principal, se le asigna el valor 0 a la bandera.
</p>

<p align="justify">
Adicionalmente, se configuró un LED de la tarjeta DEMOQE128 (puerto PTC0) para que se encendiera y se apagara cada vez que se activara la interrupción periódica. La siguiente imagen muestra el diagrama de flujo de la interrupción periódica.
</p>

<p align="center">
  <img width="197" height="300" src="https://github.com/adgp97/BOB/blob/master/Wiki/Interrupciones.png">
</p>
