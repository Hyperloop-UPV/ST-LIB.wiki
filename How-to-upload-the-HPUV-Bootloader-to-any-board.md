# What is HUPV-Bootloader?

HUPV-Bootloader is a custom bootloader developed during H8 to allow board programming via FDCAN. This bootloader can be placed in any memory area.

# How to program the bootloader on a board?
Programming the bootloader is really easy. Just download the binary (*.bin) available in the latest [release](https://github.com/HyperloopUPV-H8/HUPV-Bootloader/releases) of HUPV-Bootloader. Once downloaded, open the STM32-Programmer and go to the Erasing & Programming window.

![Screenshot_1](https://github.com/HyperloopUPV-H8/ST-LIB/assets/58437819/564c5d66-efde-4976-a5f1-306de9c1d6e6)

We then search for the binary and select it.

![Screenshot_2](https://github.com/HyperloopUPV-H8/ST-LIB/assets/58437819/21098ac9-66ba-47f9-b3c0-334f1fa99dd8)

In the box marked in the following image you must indicate the memory address where you want to upload the bootloader, in case of H8 it must be done at 0x080E0000.

![Screenshot_3](https://github.com/HyperloopUPV-H8/ST-LIB/assets/58437819/3cd28879-6a3c-4f2a-bb0b-f2c7f0f6b34d)

Check the boxes as in the following image and click on Start Programming.

![Screenshot_4](https://github.com/HyperloopUPV-H8/ST-LIB/assets/58437819/827e23a2-ee58-4713-97b8-f4eb216b75a5)

Now we must change the option bytes so that the board will find the bootloader when it enters bootmode. To do this, go to the Option Bytes window.

![Screenshot_5](https://github.com/HyperloopUPV-H8/ST-LIB/assets/58437819/73b614cc-7c21-4d7e-b1a1-3ad5ea2d9d13)

Desplegaremos la pestaña de Boot address Option Bytes

![Screenshot_6](https://github.com/HyperloopUPV-H8/ST-LIB/assets/58437819/8284b751-db87-4e98-97df-590f02a5f0f8)

Now we must change the address of the box marked in the following image to 0x80E. This way we are indicating that when the board enters bootmode it will look for the bootloader code at address 0x080E0000.

![Screenshot_8](https://github.com/HyperloopUPV-H8/ST-LIB/assets/58437819/dd492554-f2a3-4eca-afb3-fbaa4b10a36d)

After each change to the Option Bytes it is necessary to click Apply for these changes to take effect.

![Screenshot_10](https://github.com/HyperloopUPV-H8/ST-LIB/assets/58437819/7106add2-ca79-440e-abae-c1aae375c4f6)

Once these steps are done, the board is ready to be programmed!

## Optional steps

| :warning: Disclaimer          |
|:---------------------------|
|❗ The following steps must be reversed once the tests has been finalised❗|

With the above steps you have to go into bootmode to use the bootloader, this can be very inconvenient when you are constantly testing. To solve this we can change the box indicated in the following image to address 0x80E, this way the board will always be in bootmode. This way after every reboot you can enter the bootloader without having to do anything. It is very important after finishing testing to return this box to its original value (0x800).

![Screenshot_9](https://github.com/HyperloopUPV-H8/ST-LIB/assets/58437819/6e2397bb-e5da-40af-8892-0ffd7d4c7b79)




