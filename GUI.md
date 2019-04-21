# Requisitos del sistema
* Sistema operativo: Linux (probado en Manjaro)
* Python. Librerías Numpy, Matplotlib, PyQt5, PySerial.

# Comunicación Serial
La librería de comunicación con el microcontrolador com.py contiene las siguientes funciones: 
* convertDigital: Utilizada para convertir la data entrante en valores de 3V (1) y 0V (0).
```c
int convertDigital(data, max=3){
    return int(data*(max)) //convertion
}
```
* convertAnalog: Al igual que la función anterior, se utiliza para determinar el nivel de la señal analógica a partir de su representación binaria. Esto se basa en la representación de niveles de precisión.
    
```c
convertAnalog(data, max=3, min=0, bitnum=12){
    return float(data*(max-min)/(2**bitnum)) //convertion
}
```

* unframeData: Lleva a cabo el desentramado del paquete que es trasmitido por comunicación serial. Esto se realiza basándose en la estructura de la trama especificada, es decir, [[[0, D1, CH1.0], [1,D2,CH1.1], [1,D3, CH2.0], [1,D4,CH2.1]]], donde DX corresponde al bit de cada canal digital y CHX.Y corresponde a la parte baja Y=0 o parte baja Y=1, de un canal analógico X. 
```c
//frame: 4 bytes recibidos desde el microcontrolador
//channel: canal al cual se desea adquirir la data
//digital: verificación si es un canal digital o analógico
int unframeData(frame,channel=1,digital=False){
    if (channel == 1){
        if (!digital) {
            return ((frame[0] & 0x3f) << 6 ) | (frame[1] & 0x3f) // desentramado
            //segun el protocolo
        else{ 
            return (frame[0] & 0xb0) >> 6
        }
    }
    else if (channel == 2){
        if (!digital){
            return ((frame[2] & 0x3f) << 6 ) | (frame[3] & 0x3f)
        }
        else{
            return (frame[1] & 0xb0) >> 6
        }
    }
}
```
* synchronize: Se requiere para poder sincronizar el envío de las tramas desde el microcontrolodar con la interfaz gráfica en la computadora. Para llevar a cabo esto, se recibe un primer byte, verificando que el primer bit sea cero. Si esto se cumple, se procede a leer 3 bytes adicionales, y se aborta la rutina.
```c
//dataSerial: puerto serial 
void synchronize(dataSerial){
    while(True):
        b = dataSerial.read(1) // leer 1 byte
        if ((b[0] & 0x8f) >> 7 ) == 0x00{
            garbage = dataSerial.read(3) // leer 3 bytes
            break
        }
}
```
* startReceiving: Realiza el protocolo de comunicación serial utilizando las funciones antes descritas.
```c
void startReceiving(dataSerial){
    frames = dataSerial.read(4) // recibe 4 bytes
    if (((frames[0] & 0x8f) >> 7) == 0 && ((frames[1] & 0x8f) >> 7) == 1 && ((frames[2] & 0x8f) >> 7) == 1 && ((frames[3] & 0x8f) >> 7) == 1 )
    //esta linea verifica las posibles desincronizaciones que pueden ocurrir
    //la más importante siendo que el primer bit del primer byte debe estar en 0
    {
        //desentramado de la data para cada canal
        channelA1 <- unframeData(frames)
        channelA2 <- unframeData(frames,2)
        channelD1 <- unframeData(frames,1,True)
        channelD2 <- unframeData(frames,2,True)
        return channelA1,channelA2,channelD1,channelD2
    }
    else{
        //en caso de que este desincronizado realiza la rutina de sincronización
        synchronize(dataSerial)
        return 0,0,0,0
    }
}
```

# Interfaz Gráfica
<p align="justify">
La interfaz gráfica se llevo a cabo utilizando la librería PyQt5 y Matplotlib. Esta interfaz realiza un procesado de los datos adquiridos a través de la librería de comunicación para luego graficarlos utilizando Matplotlib. 
Al primer momento de inicio, se adquieren 2000 datos (16kB). Luego, y con el propósito de realizar el gráfico en tiempo real se particionó la gráfica, de tal manera que se adquieren 300 datos (2.4kB) cada 2.5ms para lograr actualizar todos los datos en 16.66ms (equivalente a 60Hz). 
Así mismo, para realizar el ajuste de los ejes, se adquieren los datos normalmente, sin embargo, si se requiere ajustar la escala del eje voltaje se realiza un ajuste por un factor a cada dato individualmente, posterior a esto se puede graficar normalmente y los datos se mostraran acorde a la escala. De igual forma, para el eje de tiempo se define una ventana de 2000 datos por cada segundo. 
Así, en una ventana de 1 segundo (100ms/div) se graficarán 2000 datos, en una ventana de 100ms(10ms/div) se graficarán 200 datos y, siguiendo esta lógica, se graficarán 20 datos o puntos para una ventana de 10ms (1ms/div).
</p>