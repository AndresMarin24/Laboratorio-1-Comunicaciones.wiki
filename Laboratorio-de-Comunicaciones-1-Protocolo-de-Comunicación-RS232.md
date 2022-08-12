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

![](https://github.com/AndresMarin24/Laboratorio-1-Comunicaciones/blob/main/wiki_Imagenes/Imagen%202.png)

Se puede ver que los tres sensores se conectan a la tarjeta. El sensor LM35 se alimenta con 5V, los cuales se toman de la tarjeta al igual que el GND. Para este sensor, el pin de voltaje de salida se conecta al pin PA0. Para el potenciómetro se conectan sus extremos a positivo y negativo, pero este sensor se alimenta con 3.3V, ya que se toman de la tarjeta y es el voltaje máximo que las entradas de la tarjeta reciben. Para el potenciómetro se utiliza el pin PC0 de la tarjeta como entrada analógica. Para el sensor Sharp tenemos una alimentación igual que la del LM35 a 5V. Para la lectura de su voltaje se conecta el cable amarillo que trae al pin PB1. Hay que recordar que para los pines que leen el voltaje de salida de los sensores hay que configurar sus registros como entrada de tipo analógica. 

El módulo CP2102 se alimenta con 5V de la tarjeta STM. El pin de Tx del módulo se debe conectar al pin PD9 de Rx de la tarjeta, y el pin Rx del módulo se debe conectar al pin PD8 de la tarjeta el cual es de tipo Tx. 

# Conceptos Teóricos

* **Señal análoga:** Al hablar de una señal análoga se puede decir que es una señal continua en el tiempo que usualmente se utiliza para realizar la transmisión de elementos de video o sonido a través de ondas sinusoidales. Dicha señal es diferenciable debido a que puede tomar valores infinitos en el tiempo, logrando reflejar la realidad física en voltios. [7]
 
![](https://github.com/AndresMarin24/Laboratorio-1-Comunicaciones/blob/main/wiki_Imagenes/Imagen%203.png) [6]

* **Señal discreta:** Son señales que aparecen cuando se realiza el muestreo de una señal analógica, dichas señales son construidas a partir de la toma de muestras en tiempos discretos, estos tiempos no necesariamente tienen que ser equidistanciados sino que se encuentran establecidos en un intervalo de tiempo dado.[8]

![](https://github.com/AndresMarin24/Laboratorio-1-Comunicaciones/blob/main/wiki_Imagenes/Imagen%204.png)

* **ADC:** Por sus siglas en inglés significa (Analog to Digital Converter), es aquel dispositivo que permite la conversión de una señal análoga en una señal discreta a través de la cuantificación y posteriormente pasa por un proceso de codificación para ser una señal digital compuesta por 1 y 0.[9]

> Dicho proceso se rige por la resolución de bits, lo cual puede ser de 6 , 8, 10 o 12 bits, esto permite establecer los niveles lógicos que tendrán disponible el ADC para tomar los valores de la señal analógica, por tanto, se dice que entre más niveles lógicos se tienen configurados más exactas será la señal obtenida. Usualmente se encuentra en microcontroladores. A continuación en la siguiente imagen se muestra el proceso del ADC:

![](https://github.com/AndresMarin24/Laboratorio-1-Comunicaciones/blob/main/wiki_Imagenes/Imagen%205.png)

* **Protocolo RS232:** Es una norma que rige los métodos para el uso de comunicación serial y consiste en el envío de datos de un bit a la vez a través de una única línea de comunicaciones.

Dicho protocolo funciona para la comunicación de dispositivos a larga distancia en configuración de serie puesto que presenta la transmisión de datos a través de líneas telefónicas en un solo cable lo que permite una comunicación más resistente al ruido de línea. Por otra parte, a cortas distancias se pueden utilizar configuraciones en paralelo que aumenta la velocidad de transmisión, la cual puede ir de 110 a 230400, pero asimismo aumenta el número de cables físicos puesto que es necesario un cable por bit. [11]

Una característica importante en esta conexión  permite un rango de voltaje de aproximadamente -25V a +25V, no obstante, los rangos de voltaje al enviar y recibir son un poco distintos. Al momento de enviar información se dice que el estado binario 0 es representado por un voltaje de +5 a +15V mientras que un estado binario 1 se representa con -5 a -15V. Sin embargo, al momento de recibir datos el estado binario 0 se encuentra entre el rango de voltaje +3 a +13V y el estado binario 1 está entre -3 a -13V.
 

![](https://github.com/AndresMarin24/Laboratorio-1-Comunicaciones/blob/main/wiki_Imagenes/Imagen%206.png)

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

![](https://github.com/AndresMarin24/Laboratorio-1-Comunicaciones/blob/main/wiki_Imagenes/Imagen%207.png)

Toma de datos Sharp.

![](https://github.com/AndresMarin24/Laboratorio-1-Comunicaciones/blob/main/wiki_Imagenes/Imagen15.png)

![](https://github.com/AndresMarin24/Laboratorio-1-Comunicaciones/blob/main/wiki_Imagenes/Imagen16.png)

Caracterización Sharp.

El código con la ecuación característica del sensor es el siguiente.

distancia=28.561*pow(prom2,-1.261); 

Por último se emplea un sensor  de tipo potencia y resistivo denominado potenciómetro, este sensor  mediante un divisor resistivo entrega una variación de voltaje y al ser de tipo rotacional es posible utilizarlo como un sensor de grados, el rango de empleo para este sensor será de 0° a 180°, donde para su caracterización se implementa un transportador con el fin de tener  una visualización más clara de los datos y para el equivalente de voltaje a grados se puede emplear dos métodos, el primero es por regla de tres y el segundo por regresión lineal, en este caso se aplica regresión como se muestra en la siguiente figura junto a su implementación física.

![](https://github.com/AndresMarin24/Laboratorio-1-Comunicaciones/blob/main/wiki_Imagenes/Imagen%209.png)

Implementación física del sensor de rotación.

![](https://github.com/AndresMarin24/Laboratorio-1-Comunicaciones/blob/main/wiki_Imagenes/Imagen17.png)

![](https://github.com/AndresMarin24/Laboratorio-1-Comunicaciones/blob/main/wiki_Imagenes/Imagen18.png)

Caracterización Potenciómetro.

El código del potenciómetro con la ecuación generada en la regresión se presenta a continuación.

grad=84.865*voltC-56.534;


La implementación física del circuito se puede ver en la figura a continuación.

![](https://github.com/AndresMarin24/Laboratorio-1-Comunicaciones/blob/main/wiki_Imagenes/Imagen%2011.png)

Implementación física del circuito.

Posterior a la implementación de los sensores se configura el ADC del microcontrolador a 10 bits y una comunicación serial USART de 9600 Baudios, esta comunicación es transmitida mediante un módulo de comunicación serial CP2102.

Para la entrega y visualización de datos se realiza una interfaz gráfica en Apache Netbeans de Java, la cual cumple con los siguientes parámetros.

* Recepción y transmisión serial de datos.
* Disposición de configuración de parámetros para su comunicación.
* Representación gráfica de los datos muestreados.
* visualización de las magnitudes de los sensores. 
* Pulsadores digitales para la selección del sensor que se requiere visualizar.
* Pulsador de actualización de datos y presentación de las tres señales continuamente.

En la siguiente imagen se presenta la interfaz desarrollada con la descripción de cada una de sus partes.

![](https://github.com/AndresMarin24/Laboratorio-1-Comunicaciones/blob/main/wiki_Imagenes/Imagen%2012.png)

Interfaz gráfica.

# Conclusiones

La aplicación de RS232 resulta más eficiente que una comunicación serial convencional, ya que esta puede ser implementada para largas distancias evitando problemas cómo la impedancia de los cables y deformación de las señales, gracias a su incremento de voltaje de 5v a -10 y +10 voltios debido al bombeo de la configuración de los capacitores del integrado max232.

Con el desarrollo de la interfaz creada en Java, es de resaltar que no es posible transmitir y presentar la información al mismo tiempo, ya que al tratarse de una comunicación serial y no paralela la información es continua de la otra, pero al tratarse de una transmisión rápida simula una codificación paralela por lo que los tiempos son aproximados y no exactos.

# Bibliografía

[1] ST Microelectronics Inc., “STM32F765xx, STM32F767xx Datasheet,” no. May, 2017, [Online]. Available: https://pdf1.alldatasheet.com/datasheet-pdf/view/933989/STMICROELECTRONICS/STM32F767ZI.html.

[2] Naylamp Mechatronics, “Sensor de Temperatura Analógico LM35” https://naylampmechatronics.com/sensores-temperatura-y-humedad/234-sensor-de-temperatura-analogico-lm35.html#:~:text=LM35%20es%20un%20sensor%20de,una%20precisi%C3%B3n%20de%200.5%C2%BAC.

[3] Antony Garcia Gonzalez.  ¿Qué es y cómo funciona un potenciómetro? 2016.
http://panamahitek.com/que-es-y-como-funciona-un-potenciometro/

[4] SHARP. “GP2Y0A21YK0F” https://global.sharp/products/device/lineup/data/pdf/datasheet/gp2y0a21yk_e.pdf

[5] Silicon Labs “SINGLE-CHIP USB-TO-UART BRIDGE” https://www.sparkfun.com/datasheets/IC/cp2102.pdf

[6] "Señal Analogica". Wikia Informatica y Computacion. [https://informatica-computacion.fandom.com/es/wiki/Señal_Analogica](https://informatica-computacion.fandom.com/es/wiki/Se%C3%B1al_Analogica)

[7] Equipo de expertos en ciencia y tecnología. "Diferencias entre señal analógica y digital". VIU. https://www.universidadviu.com/int/actualidad/nuestros-expertos/diferencias-entre-senal-analogica-y-digital

[8]::DIE:: Departamento de ingenieria en comunicación. "Señales continuas, discretas y digitales". Portal de recursos ::DIE::. https://uapa.cuaieed.unam.mx/sites/default/files/minisite/static/f7ca9e2a-30de-4211-a98d-43df5025d462/Sistemas_senales/index.html

[9]Electrotec. "ADC - Convertidores analógicos a digitales". Electrotec. https://electrotec.pe/blog/adc

[10] "Sistemas de Comunicación". IU Webmaster redirect. http://tesis.uson.mx/digital/tesis/docs/22070/Capitulo2.pdf

[11] J. Yang. "El protocolo RS-232". SZ Tenveo Video Technology Co.,Ltd. https://www.tenveo-video-conference-es.com/info/how-rs232-serial-communication-works-33863320.html

[12] "Comunicaciones digitales: Protocolos Seriales (uC)". TecNM Campus Querétaro – Ciencia y Tecnología. http://www.itq.edu.mx/carreras/IngElectronica/archivos_contenido/Apuntes%20de%20materias/ETD1022_Microcontroladores/4_SerialCom.pdf






