Para la creación y sintetización del proyecto, se utiliza CodeWarrior Development Studio V10.6 junto con la herramienta Processor Expert. 

Al comienzo del proyecto se seleccionó el microcontrolador MC9S08QE128 y se configuró la frecuencia del reloj del bus interno a 7.4 MHz.

Se utilizaron los siguientes componentes de la librería de Processor Expert:

* **ADC**: conversor analógico/digital. 
Canal analógico 0 y 1 a los puertos PTA0 y PTA1, respectivamente; resolución de 12 bits y tiempo de conversión 5.75 us.
* **AsynchroSerial**: comunicación serial asíncrona. Ancho del buffer de salida de 8 bytes, tasa de baudios 115200.
* **BitIO**: entrada/salida de un bit. Puertos PTA6 y PTA7 configurados como entrada y asignados a los canales digitales D0 y D1, puerto PTC0 configurado como salida (LED parpadeante). El microcontrolador opera con lógica negativa.
* **TimerInt**: interrupción periódica. Período de interrupción de 0.5 ms.

La siguiente imagen muestra el diagrama de flujo del programa.

![Programa](https://github.com/adgp97/BOB/blob/master/Wiki/Programa_principal.png)