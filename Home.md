Welcome to the Pong-Game-Project wiki!

El propósito de este proyecto es el de usar un acelerómetro como un simulador del juego Pong. Un juego en el que el jugador controla una paleta de manera vertical u horizontal en la pantalla. La meta es alcanzar un puntaje determinado. El puntaje aumentara a medida que la pelota rebote en la paleta. El jugador pierde si no logra darle a la pelota con la paleta. Este cuenta con tres vidas y tiene la posibilidad de activar características especiales del juego para alcanzar el puntaje meta mas rápido.

Si el usuario le pega con la pelota a un objeto especial tiene la opción de activar dos pelotas simultaneamente en el juego y a medida que logra golpearlas con la paleta el puntaje aumenta mas rápido que si solo hubiera una pelota. También esta la posibilidad de cambiar la velocidad de la pelota o invertir los controles de movimiento de la paleta para poder aumentar la cantidad de puntos que se gana al golpear la pelota.

 Al principio habíamos planteado modelar el movimiento de la mano transmitiendo la señal de aceleración del acelerómetro para después integrarla y obtener como resultado la posición de la mano. Sin embargo, aprendimos que es más fácil controlar la paleta del juego a través del estudio de la variación de los ángulos del acelerómetro con respecto a la posición original. Esto se hace a través de la representación del acelerómetro con un diagrama de cuerpo libre, estudiando cada componente de la aceleración respectiva a cada eje. Los ángulos utilizados con esta técnica son llamados Ángulos de Euler. 

Cabe destacar, que no optamos por la obtención de la posición del acelerometro dado a que hay trabajos de diversos autores que afirman que estas integrales son muy complejas de realizar dado a que el acelerómetro siempre está recibiendo ruido y esta se va integrando constantemente. Estas integrales se denominan Integrales de Verlet.
Para la alimentación del circuito se usa un adaptador de corriente domestica a voltaje DC, el cual es limitado a través de dos circuitos que proporcionan en su salida un voltaje de 5V y 3V respectivamente. El primero se usa para el circuito de protección que está entre el acelerómetro y el microcontrolador y el segundo para los sensores.
El circuito de aislamiento limita la entrada a un voltaje entre 0V y 3V para proteger al microcontrolador de fallos externos.

Para el procesamiento de de la señal recibida por el DEMOQE primero nos enfocamos en encriptar a través de Processor Expert - CodeWarrior la información para poder diferenciar entre valores distintos. Esto lo hicimos usando tres tramas de 8 bits: La primera trama es un encabezado fijo (F1 en hexadecimal), el primer bit de las otras dos tramas es cero, el segundo y tercer bit de la segunda trama contiene los bits de los dos sensores digitales, y los bits restantes se usan para la información del canal analógico.
En la siguiente etapa, el computador recibe la información a través del puerto serial y esta es decodificada y graficada con Processing.

Antes de transmitir los datos recibidos por el DEMOQE a través del puerto serial al computador, primero se encriptan los datos:

La metodología empleada se basa en enviar 5 bytes, como es consabido cada byte contiene 8 bits. El primer byte es el encabezado, el cual es necesario para distinguir entre recolectas de datos diferentes. Por otro lado, los siguientes dos bytes se usan para la adquisición de dos señales digitales y 1 una señal analógica. Los bytes restantes se usan para una segunda señal analógica canal. Para mostrarlo de una manera menos compleja, se puede apreciar el siguiente esquema:

0xF2 [0][D1][D2][A11][A10][A9][A8][A7]   [0][A6][A5][A4][A3][A2][A1][A0]   [0][D3][D4][B11][B10][B9][B8][B7]   [0][B6][B5][B4][B3][B2][B1][B0] 

D representan canales digitales
A, B representan canales digitales    [A1]  cada valor entre corchete es un bit

0xF2   (Se utiliza 2 para representar que se van a enviar dos canales analógicos).

