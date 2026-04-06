# TCP

1. La dirección IP de la computadora que realiza la transferencia del archivo es *192.168.1.102* y el número de puerto es *1161*.  

2. La dirección IP de gaia.cs.umass.edu es *128.119.245.12*, envía y recibe los segmentos TCP en el puerto *80*.

3. El número de secuencia del segmento usado para iniciar la conexión es *232129012*. Se lo puede identificar como un segmento *SYN*, ya que tiene seteada la flag SYN en 1 (0x002).

4. El número de secuencia del segmento enviado por el servidor al cliente es *883061785*.   
El valor del campo Acknowledgement es *232129013*, uno mas que el número de secuencia del segmento usado para iniciar la conexión, indicando que éste último fue recibido y se espera el siguiente.  
Se identifica al segmento como SYNACK dado que las flags *SYN* y *ACK* estan seteadas en 1 (0x012).

5. El número de secuencia del segmento TCP que contiene el comando HTTP POST es *232129013*.   

6.  
	| Orden | Nro Secuencia | Tiempo Envio | Tiempo ACK | RTT | Estimated RTT |
	|:-----:|:-------------:|:------------:|:----------:|:---:|:---:|
	|1|232129013|0.026477s|0.053937s|0.02746s|0.027460s|
	|2|232129578|0.041737s|0.077294s|0.035557s|0.028472s|
	|3|232131038|0.054026s|0.124085s|0.070059s|0.033670s|
	|4|232132498|0.054690s|0.169118s|0.114428s|0.043765s|
	|5|232133958|0.077405s|0.217299s|0.139894s|0.055781s|
	|6|232135418|0.078157s|0.267802s|0.189645s|0.072514s|
  
7. La longitud del primer segmento es de *565* bytes y el resto de los segmentos tiene una longitud de *1460* bytes.   

8. El monto mínimo disponible de window size advertido por el servidor es de *5840* bytes. No ocurre estrangulamiento del emisor por falta de espacio en el buffer del receptor, sino que el buffer llega a crecer hasta *62780* bytes.  

9. No hay ningún segmento retransmitido en el archivo de la traza. Esto se puede constatar revisando que el cliente no haya enviado al servidor dos segmentos con el mismo número de secuencia, ya que de ser así, el segundo segmento sería una retransmisión.  

10. El receptor en un ACK suele reconocer *1460* bytes, lo que equivale a un segmento. Hay casos en los que reconoce *2920* bytes, asintiendo dos segmentos en un único ACK.  

11. El throughput de la conexión TCP se calcula considerando el volumen total de datos transmitidos sobre el tiempo total que tomó la transferencia desde el primer segmento hasta el último acknowledge.  

	* **Volumen de datos:** 164.090 bytes (164.091 - 1)
	* **Tiempo inicial:** 0,026477 s (Paquete 4)
	* **Tiempo final:** 5,651141 s (Paquete 206)
	* **Intervalo de tiempo:** 5,624664 s

	El throughput promedio de la conexión fue de **29.173,20 bytes/s**.