# Implementación
El sensor que se muestra esta en modo encoder, el encoder deberá de tener solo un corte para que el sistema embebido pueda leer la frecuencia de los pulsos.
![Encoder](https://github.com/Xtriker/Lector_RPM/blob/master/Documentacion/Encoder.jpg)

El sistema puede leer RPM arriba de 9999 cuentas, el display cambiará automáticamente el punto decimal indicando el valor de kilos; en la imagen de abajo es posible ver el valor de 28,300 revoluciones por minuto, quitando el ultimo digito para tener un poco más de precisión en el sistema. El pulsador que sirve para realizar una nueva lectura, ya que por defecto, realiza un promedio de las lecturas de la frecuencia para obtener una lectura lo mas exacta posible, cuando el promedio de las lecturas termina, realiza el cálculo y despliega el valor final a los displays de 7 segmentos.

![Lectura RPM](https://github.com/Xtriker/Lector_RPM/blob/master/Documentacion/Lectura.jpg)