Se implementó el software Processing como interfaz grafica para visualizar los valores leído por puerto serial de las señales de entrada luego de ser decodificadas.

Se aplicó una señal sinusoidal de 2 Vp-p de amplitud a diferentes frecuencias, para verificar el comportamiento:
![](https://drive.google.com/open?id=1aWH0LWnU4AWTyOy30264K7hCL47cqJON)
Sinusoide a 4Hz 

Sinusoide a 1028Hz

Sinusoide a 2024Hz

Además se emplea un acelerámetro, se realiza la lectura de la señal de salida de este, el cual se encuentra en un rango de voltajes que representa las gravedades  a la cual es afectado el eje coordenado en cuestión. Cuando el acelerometro esta en estado estacionario, es decir, ninguno de los ejes esta sometido a una gravedad, la señal de salida del sensor es un voltaje constante de 1.65V, una vez este se encuentra en movimiento y este voltaje puede aumentar o disminuir en rangos de 800mV por cada gravedad (9.8 m/s).

Se muestra la señal del sensor en estado estacionario.

Las siguientes gráficas corresponden a la variación de la aceleración sobre el eje X ante movimientos aleatorios.