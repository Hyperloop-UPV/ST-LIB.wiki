# CONFIGURATION NEEDED FOR ETHERNET
This section is based upon [this](https://docs.google.com/document/d/1-6Bqsr3gicfDF1izugoqS8m9gcl9ZHOhF0PPaLRgR5M/edit) document written by Pablo, which explains how to make an Ethernet project from scratch. 


### Modify preprocessor symbols on compiler
Ethernet needs the macro DATA_IN_D2_SRAM both in C and C++ in order for it to work 

To add this macro in STM32cubeIDE: 
<img src="https://github.com/HyperloopUPV-H8/ST-LIB/assets/116189892/4f0d4069-fd3a-4d39-bcf7-4a7c6a48439f", alt="Captura1", width=200>
![Captura1](https://github.com/HyperloopUPV-H8/ST-LIB/assets/116189892/4f0d4069-fd3a-4d39-bcf7-4a7c6a48439f)
![captura2](https://github.com/HyperloopUPV-H8/ST-LIB/assets/116189892/df41505f-77f4-4a84-be45-503b895d6c7f)
![Captura3](https://github.com/HyperloopUPV-H8/ST-LIB/assets/116189892/e76bcf12-8b56-4eb7-8bc0-b786da904c0a)

### Modify the Flash linker script 
The linker script defines the layout of the memory inside the microcontroller, and we need an space inside the Flash in order for Ethernet to work. For that, we will add to the linker script _STM32H723ZGTX_FLASH.id_ these lines: 

```
  /* ETH_CODE: add placement of DMA descriptors, rest is used by RX_POOL */
  .lwip_sec (NOLOAD) :
  {
    . = ABSOLUTE(0x30000000);
    *(.RxDecripSection) 
    
    . = ABSOLUTE(0x30000100);
    *(.TxDecripSection)
    
  } >RAM_D2
```

### Fixes on lwip and ethernet

#### Flag 15 bug

There is a bug on LWIP that changes the flag that defines the state of the base data structure used for all the interfaces. 
If a long enough time passes without any activity on any interface, the netif changes the flag to a 15, which isn t a defined state for the flag. 
This workaround will reset the data structure if that were to happen. 

On lwip.c, inside the MX_LWIP_PROCESS, on the USER CODE 4_3 space, add the next lines: 

```
void MX_LWIP_Process(void)
{
/* USER CODE BEGIN 4_1 */
/* USER CODE END 4_1 */
  ethernetif_input(&gnetif);

/* USER CODE BEGIN 4_2 */
/* USER CODE END 4_2 */
  /* Handle timeouts */
  sys_check_timeouts();

  Ethernet_Link_Periodic_Handle(&gnetif);

/* USER CODE BEGIN 4_3 */
  if(gnetif.flags == 15){
	 netif_set_up(&gnetif);
  }
/* USER CODE END 4_3 */
}
```
