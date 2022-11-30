# Introduction 

| :warning: Disclaimer          |
|:---------------------------|
| This tutorial has only been tested on linux systems     |

At some point, it would have been good for all of us to be able to use the `printf` function as if the code were running on our computer. The objective of this article is to explain how we can make this function work in an STM32CubeIDE console.

To make `printf` work in our computer is more complex than it may seem because what we want is that `printf` writes in a terminal that is in a different computer to the one that is executing the code. To achieve this we have to make that `printf` can communicate with our computer, and to make it comfortable this must be through the own cable with which we programmed the microcontroller. This can be achieved using UART.

# Tutorial

The following tutorial is divided in two parts. 
* The first part explains the code needed for the `printf` function to send messages via UART.
* The second part explains how to prepare an STM32CubeIDE console to receive and display the messages.

## Part 1 - Necessary code
In this part we will see how to configure the UART and the code that we must add to make the messages be sent by UART.

The first thing we have to take into account is that we must have a UART configured that has the same pins that we use to program the microcontroller. If we are using a Nucleo this configuration is done by default when creating the project. The recommended options for the UART are those that can be seen in the following figure.

![printf_tuto_7](https://user-images.githubusercontent.com/58437819/204689404-5ddc9f6a-fbba-41e9-beb9-e0bd051d1e14.png)

Once we have the ioc correctly we will only have to generate code.

In order to send the messages by UART we will have to overwrite the `_write()` function of the standard C library.

To do this we will add the following code in the "_User code 4_" of the `main.cpp` file:

```cpp
#ifdef __cplusplus
extern "C" {
#endif

int _write(int file, char *ptr, int len)
{
    HAL_UART_Transmit(&huart3, (uint8_t*)ptr, len, 1000);
    return len;
}

#ifdef __cplusplus
}
#endif
```
Finally we must disable the output buffer in order to print the messages inmediatly. To do this we must add the following code to the _User code 1_ or in the _User code 2_:
```cpp
setvbuf(stdout, NULL, _IONBF, 0);
```
## Part 2 - Console configuration

To prepare a console capable of receiving data through UART is as simple as following the steps below:

1. The first thing we have to do is to connect the microcontroller to our computer.

2. Then we open the STM32CubeIDE.

3. We select the project in which we want to use `printf`.

4. Now we must click on _Open Console_ and select _3 Command Shell Console_ as you can see in the following figure.

![printf_tuto_1](https://user-images.githubusercontent.com/58437819/204686972-39ed5690-c189-4aae-afe3-45b9d6c5d32b.png)

5. Next we must select the options shown in the following figure and click on _New_.

![printf_tuto_2](https://user-images.githubusercontent.com/58437819/204687116-4b12a345-77ab-48c8-ae8d-b9ed2415c6a9.png)

6. Fill in all the data as shown in the following figure. The name is recommended to be as descriptive as possible as shown. The serial port that you must select will probably be called the same as the one in the figure, it is also possible that it is called `/dev/ttyUSBx` or `/dev/ttyACMx` where the x's must be replaced by the corresponding number. To get the serial port you must have the microcontroller connected. One way to see which one is yours in your case is to use the following command in a linux terminal `ls /dev/tty*` with the microcontroller connected and not connected, in this way observing which one is the one that varies you will know which one is yours. The baud rate and the rest of the options must be exactly the same as the one used by the UART of the microcontroller.

![printf_tuto_3](https://user-images.githubusercontent.com/58437819/204687965-99ac16cd-4549-4c1d-b8b7-68da9e2b0095.png)

7. Once everything finished we give to finish and accept. Next the console will be created and we will be able to select it as it is seen in the following image, if we want to anchor this console so that always this visible we will have to click in the icon that there is to the left of the one to select the console.

![printf_tuto_4](https://user-images.githubusercontent.com/58437819/204688494-42781f18-c0c9-4be2-9f49-8986319eba41.png)

8. Finally if everything went well you should see the console with the message _CONNECTED_.

![printf_tuto_5](https://user-images.githubusercontent.com/58437819/204688744-16b453e2-a924-4dc1-9de7-76a5518842ba.png)

# Conclusion

As you may have seen it is relatively simple to set everything up and the reward is great. The `printf` opens up a world of testing possibilities unimaginable without it. It is a very reliable way to receive feedback on what is happening.

If you have followed all the steps you can now write your first program that makes use of this function. The simplest possible one is to send a Hola Mundo!
```cpp
printf("Hola Mundo!")
```
When this program is executed you will be able to see in your console (make sure you have selected the one we have just created) the message.

![printf_tuto_6](https://user-images.githubusercontent.com/58437819/204691259-ff46f19a-a937-4c91-b158-c7947a759841.png)

