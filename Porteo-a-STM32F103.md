# Cambio de microcontrolador

Si se quiere usar estas librerías en STM32F103 es necesario copiar la carpeta `Aplicaciones` a la carpeta `Core`, despues de eso es necesario colocar la librería principal de todo el proyecto en la sección `/* USER CODE BEGIN Includes */` quedando 
`#include "../Aplicaciones/Librerias.h"`; por ultimo solo se tendría que colocar la funcion `app_Tacometro();` en el bucle infinito `while(1)`
![](https://github.com/Xtriker/Lector_RPM/blob/master/Documentacion/Funcion_principal.png)
## En caso de fallo
Si no funciona todo lo anterior será necesario buscar las librerías `#include "stm32xxxx_hal_gpio.h"` y `#include "stm32f1xx_hal_tim.h"` respectiva al microcontrolador y colocarlas en `app_Despliegue.h` y `app_Frecuencia.h`