## Los problemas que nos podemos encontrar usando la FLASH son los siguientes:
- Lo primero, hay que tener en cuenta que la FLASH es bastante delicada, un fallo en la alimentación o que esta sea inestable durante un proceso de borrado, escritura o incluso cuando esta no esta realizando ninguna operación podría causar problemas. 

- Hay que tener en cuenta que programar con el debuguer, desde el STM32Cube o desde el STM32Programmer,  mientras la FLASH estaba en uso (escibiendo o borrando) puede traer problemas. Es posible que el valor de la FLASH quede modificado y/o alguna flag quede en estado indeterminado y en cuanto intentamos leer o progamar la FLASH el MCU entra en hard fault.

- Cuando se quiere programar desde el STM32Programmer es muy importante deshabilita la opción de _Run after programming_ porque esta opción por algún motivo que no he podido determinar provoca que el MCU entre en hard fault.

![image](https://user-images.githubusercontent.com/58437819/198088304-3a5df0b9-a4b5-4c4f-94ae-d6ca1da710dc.png)


## Como solucionar problemas:

- Si lo anterior ocurre (el MCU entra en hard fault cada vez que queremos usar una funcion del módulo) la solución normal es ir al STM32Programmer, seleccionar la ventana _Erasing&Programming_ en el apartado de _Erase flash memory_ seleccionaremos los sectores del 4 al 7 o los que estabamos modificando (no recomiendo modificar ninguno inferior para evitar escrbir por encima del programa) y finalmente le daremos al botón de _Erase selected sectors_. 

![image](https://user-images.githubusercontent.com/58437819/198082873-40c0157c-bd53-48d9-ad21-3614926af285.png)

-   Un indicador común de que la FLASH tiene algún problema es observarla desde el STM32Programmer y observar patrones de 0x00000000 y 0xFFFFFFFF alternados cada ciertos bytes.

- Si has realizado y comprobado lo anterior y la placa sigue entrando en hard fault seguramente no sea causado por la memoria FLASH.

## Consejos para evitar problemas:

- Estaría bastante bien que las placas de este año tengan alguna forma para indicar que alguna operación en la FLASH esta en marcha para evitar que se realicen operaciones que puedan corromper la FLASH.

- También es importante que cuando una placa reciba la orden de saltar al bootloader, antes compruebe que ninguna operación se esta realizando en la FLASH y esperar a que acabe si alguna esta en marcha antes de saltar. 

## Problemas conocidos del módulo:

Al escirbir en dos páginas distintas a la vez consume 256KB de ram en vez de los 128KB que consume al escribir solo una. Esta ineficiencia se puede corregir si fuese necesario, aunque para el uso esperado de esta libreria no deberia ser un problema.