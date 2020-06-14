Welcome to the Lector_RPM wiki!

# *Puertos de entrada y salida*

![Pin in/out usados en la STM32L412RB-P](https://github.com/Xtriker/Lector_RPM/blob/master/Documentacion/PIN_OUT.png)

De acuerdo con los nombres tomados en la imagen de arriba, son los pines usados para la lectura de los traductores y la impresión de los datos en el display de 7 segmentos; si se quieren cambiar estos pines, simplemente es necesario quitar el pin con el nombre, cambiarlo al pin deseado y colocar el mismo nombre que tenia el pin anterior, esto se debe a que  esta definido en las macros en el archivo de cabecera `"main.h"`. Todo esto se debe de hacer en la interfaz grafica _"Device Configuration Tool"_.
Es posible usar este código para el microcontrolador Bluepill (STM32F103), ya que se realizó un porteo a este.

## Lista de pines
| Número  | Nombre Pin | Nombre Puerto | Número de Pin | Entrada/Salida |
| ------- | --- | ------ | ------ | ----- |
| 0 | Segmento_E_Pin  | GPIOC | 4 | Salida |
| 1 | Segmento_D_Pin  | GPIOA | 0 | Salida |
| 2 | Segmento_H_Pin  | GPIOC | 8 | Salida |
| 3 | Segmento_C_Pin  | GPIOC | 2 | Salida |
| 4 | Segmento_G_Pin  | GPIOC | 7 | Salida |
| 5 | Segmento_3_Pin  | GPIOB | 4 | Salida |
| 6 | Segmento_B_Pin  | GPIOC | 1 | Salida |
| 7 | Segmento_2_Pin  | GPIOB | 5 | Salida |
| 8 | Segmento_1_Pin  | GPIOA | 12 | Salida |
| 9 | Segmento_F_Pin  | GPIOC | 6 | Salida |
| 10 | Segmento_A_Pin  | GPIOA | 8 | Salida |
| 11 | Segmento_0_Pin  | GPIOA | 10 | Salida |
| 12 | Entrada_Pin  | GPIOB | 6 | Entrada |
| 13 | Detener_Pin  | GPIOC| 10 | Entrada |

Estos son los pines de salida/entrada tomados para la realización del proyecto, si tiene experiencia en la declaración de puertos mediante código, es posible editar las macro en la línea 61 del archivo de cabecera `"main.h"`.

## Configuración del Timer 
La velocidad del Timer deberá ser colocada a 45MHz y este deberá ser el Timer2, ya que se esta realizando una lectura de 1ms (en el PIN 6 GPIOB) para determinar la frecuencia de oscilación del drill.

![Configuración del reloj del Timer](https://github.com/Xtriker/Lector_RPM/blob/master/Documentacion/Timer.png)
#

# Diagrama esquemático
![](https://github.com/Xtriker/Lector_RPM/blob/master/Documentacion/Esquematico.png)

Diagrama de conexión a los displays de 7 segmentos, cada segmentos fue calculado con una resistencia de 100Ohms, estos displays son de cátodo común; es necesario colocar un transistor del tipo NPN en cada uno de los displays, y su resistencia en base de 1K2, es recomendable el uso de una fuente externa para alimentar los displays.
