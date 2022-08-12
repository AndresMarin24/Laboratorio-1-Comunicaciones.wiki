**Elaborado por Sara María Sanchez Rey, Daniel Rodriguez Cuervo, Andres Juan Marin Contreras & Tatiana Valentina Vargas**

# Descripción
En este proyecto se muestra el desarrollo de una interfaz en Java para mostrar las señales obtenidas de unos sensores por transmisión RS232. Para realizar esto se utiliza la tarjeta STM32F767, la cual por medio de conversores ADC recibe las señales de voltaje para cada sensor. La tarjeta envía estas señales obtenidas de los sensores al computador utilizando el protocolo RS232 utilizando el módulo serial CP2102 con el USART de la tarjeta.  

Posteriormente se realiza una interfaz gráfica en la cual se pueden observar las tres señales obtenidas. En esta interfaz se encuentran 4 botones, donde 3 de estos son para actualizar cada una de las señales, y el último es para actualizar las tres al tiempo. 

Se caracterizan los tres sensores utilizados para poder conocer el valor de las variables de distancia, desplazamiento angular y temperatura, medidas con un sensor SHARP, un potenciómetro y un LM35 correspondientemente. 

# Materiales
Para el desarrollo de este proyecto se usa la tarjeta STM32F767, la cual es un sistema embebido con 144 pines de control y un Cortex Arm M7 con una frecuencia 216 MHz. Cuenta con una memoria de 2 MB. Este microcontrolador se puede programar utilizando ST-LINK con el entorno de programación Keil MDK-ARM, con el lenguaje de programación de primer nivel C++ [1]. 
También se van a utilizar 3 diferentes sensores:

* Sensor de Temperatura: Para medir la temperatura se va a utilizar un sensor LM35, el cual es de tipo analógico y lineal. Tiene un rango entre -55ºC hasta 150ºC, y una resolución de 10mV/°C [2].
* Sensor de Desplazamiento Angular: Para medir el desplazamiento angular se utiliza un potenciómetro, el cual con las variaciones en su posición, tiene una variación en su resistencia variando el voltaje de su salida. Esta variación de voltaje puede ser expresado como la variación del ángulo o rotación que tiene el potenciómetro. Este sensor mide un ángulo de 0° a 180° [3].

![](https://github.com/AndresMarin24/PRUEBA/blob/main/wiki_Imagenes/Imagen%201.png)

Para realizar la comunicación serial entre la tarjeta y el computador se utilizó el módulo CP2102. Este módulo integra el funcionamiento del protocolo RS232 para transferir datos USB-USART. El módulo ayuda a transferir y enviar datos desde la tarjeta STM al computador y del computador a la tarjeta. Utiliza comunicación de tipo serial [5]. 

También para el desarrollo de este proyecto se utilizaron diversos cables de tipo Jumpers y borneras. También se utilizó un transportador y una regla para caracterizar los sensores. 

Para visualizar las señales obtenidas de los sensores se utiliza el lenguaje de programación Java en el entorno de Apache Netbeans para crear una interfaz gráfica y poder visualizar las variables de distancia, rotación y temperatura. Igualmente para programar la tarjeta STM se utiliza Keil uVision5. 

# Esquema

El esquema para este proyecto se muestra a continuación:

## IMAGEN 2

Se puede ver que los tres sensores se conectan a la tarjeta. El sensor LM35 se alimenta con 5V, los cuales se toman de la tarjeta al igual que el GND. Para este sensor, el pin de voltaje de salida se conecta al pin PA0. Para el potenciómetro se conectan sus extremos a positivo y negativo, pero este sensor se alimenta con 3.3V, ya que se toman de la tarjeta y es el voltaje máximo que las entradas de la tarjeta reciben. Para el potenciómetro se utiliza el pin PC0 de la tarjeta como entrada analógica. Para el sensor Sharp tenemos una alimentación igual que la del LM35 a 5V. Para la lectura de su voltaje se conecta el cable amarillo que trae al pin PB1. Hay que recordar que para los pines que leen el voltaje de salida de los sensores hay que configurar sus registros como entrada de tipo analógica. 

El módulo CP2102 se alimenta con 5V de la tarjeta STM. El pin de Tx del módulo se debe conectar al pin PD9 de Rx de la tarjeta, y el pin Rx del módulo se debe conectar al pin PD8 de la tarjeta el cual es de tipo Tx. 

# Conceptos Teóricos

* **Señal análoga:** Al hablar de una señal análoga se puede decir que es una señal continua en el tiempo que usualmente se utiliza para realizar la transmisión de elementos de video o sonido a través de ondas sinusoidales. Dicha señal es diferenciable debido a que puede tomar valores infinitos en el tiempo, logrando reflejar la realidad física en voltios. [ ] 

* **Señal discreta:** Son señales que aparecen cuando se realiza el muestreo de una señal analogica, dichas señales son construidas a partir de la toma de muestras en tiempos discretos, estos tiempos no necesariamente tienen que ser equidistanciados sino que se encuentran establecidos en un intervalo de tiempo dado.

* **ADC:** Por sus siglas en inglés significa (Analog to Digital Converter), es aquel dispositivo que permite la conversión de una señal análoga en una señal discreta a través de la cuantificación y posteriormente pasa por un proceso de codificación para ser una señal digital compuesta por 1 y 0.

> Dicho proceso se rige por la resolución de bits, lo cual puede ser de 6 , 8, 10 o 12 bits, esto permite establecer los niveles lógicos que tendrán disponible el ADC para tomar los valores de la señal analógica, por tanto, se dice que entre más niveles lógicos se tienen configurados más exactas será la señal obtenida. Usualmente se encuentra en microcontroladores. A continuación en la siguiente imagen se muestra el proceso del ADC:


* **Protocolo RS232:** Es una norma que rige los métodos para el uso de comunicación seria y consiste en el envío de datos de un bit a la vez a través de una única línea de comunicaciones.

Dicho protocolo funciona para la comunicación de dispositivos a larga distancia en configuración de serie puesto que presenta la transmisión de datos a través de líneas telefónicas en un solo cable, mientras que a cortas distancias se pueden utilizar configuraciones en paralelo que aumenta la velocidad de transmisión pero asimismo aumenta el número de cables físicos puesto que es necesario un cable por bit. 

# Resultados

Inicialmente para el desarrollo de esta práctica y posterior a la selección de los sensores, es necesario caracterizar los que sean necesarios para el correcto muestreo del ADC y poder entregar datos acordes a las magnitudes físicas que estos miden.
El primer sensor se trata del lm35, que como ya se describe anteriormente es de tipo lineal, por lo que la señal entregada por éste es únicamente amplificada por código para que corresponda con el valor deseado, como se presenta a continuación.

temp=10*prom1;

La variable auxiliar «prom1» es proveniente de un filtro digital el cual genera el promedio de la señal recibida por el ADC, esto para evitar picos en el resultado final y de esta forma poder obtener una señal más limpia, véase el código a continuación.

for(int i=0; i<10000; i++){
prom1=voltA+prom1;
}
	prom1=prom1/10000;

El siguiente sensor a comunicar es de tipo óptico llamado Sharp, estos sensores por lo general varían sus características independiente del fabricante, por lo que es necesario encontrar la ecuación que los representa, para ello se tabulan datos de voltaje con respecto a diferentes distancias y mediante regresión lineal se encuentra su ecuación característica, como se presenta a continuación.







