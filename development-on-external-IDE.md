## Quick VS Code Setup:
```
cd ST-LIB/build
cmake ../
mv compile_commands.json
```
Then go to VS Code:

_**Ctrl+Shift+P**_

_**C/C++ Edit Configurations (UI)**_
![image](https://user-images.githubusercontent.com/59616818/224637462-f9c3047d-5a8a-4a74-b03e-4b3fe1bbaf27.png)
![image](https://user-images.githubusercontent.com/59616818/224637277-297e5e17-43c8-4a7f-a88a-508ddc553e4d.png)




## VS code:
![image](https://user-images.githubusercontent.com/59616818/215046782-af1c4626-7bd3-45fb-96c3-1bdc7a2d079c.png)

## Doom Emacs:
![image](https://user-images.githubusercontent.com/59616818/215046908-916f3781-2480-4bbf-ac14-57e97b0a9385.png)



# Autocompletion
To generate autocompletion files, we need to build the project and generate metadata files to be used with ccls server. First configure a CMakelists.txt in the root dir of your project.

### ST-LIB config file:
```cmake
make_minimum_required (VERSION 3.4)
project (ST-LIB)

set(CMAKE_CXX_STANDARD 20)
set(CMAKE_CXX_STANDARD_REQUIRED True)
set(CMAKE_EXPORT_COMPILE_COMMANDS ON)

add_library(st-lib STATIC Src/ST-LIB.cpp)

target_include_directories(st-lib PUBLIC
  Drivers/CMSIS/Device/ST/STM32H7xx/Include
  Drivers/CMSIS/Include
  Drivers/STM32H7xx_HAL_Driver/Inc
  Drivers/STM32H7xx_HAL_Driver/Inc/Legacy
  Middlewares/Third_Party/LwIP/src/include
  Middlewares/Third_Party/LwIP/system
  Middlewares/Third_Party/LwIP/src/netif/ppp
  Middlewares/Third_Party/LwIP/src/include/lwip
  Middlewares/Third_Party/LwIP/src/include/lwip/apps
  Middlewares/Third_Party/LwIP/src/include/lwip/priv
  Middlewares/Third_Party/LwIP/src/include/lwip/prot
  Middlewares/Third_Party/LwIP/src/include/netif
  Middlewares/Third_Party/LwIP/src/include/compat
  Middlewares/Third_Party/LwIP/src/include/compat/posix
  Middlewares/Third_Party/LwIP/src/include/compat/posix/arpa
  Middlewares/Third_Party/LwIP/src/include/compat/posix/net
  Middlewares/Third_Party/LwIP/src/include/compat/posix/sys
  Middlewares/Third_Party/LwIP/src/include/compat/stdc
  Middlewares/Third_Party/LwIP/system/arch
  Drivers/BSP/Components
  LWIP/App
  LWIP/Target
  Inc
  Inc/HALAL/Models
  Inc/HALAL/Services
  Inc/ST-LIB_LOW
  Inc/ST-LIB_HIGH
)
```

Then create a build dir and open a terminal there. The terminal should now be in _ST-LIB/build_:
```
cmake ../
cmake --build .
```
Finally, you need to move your _compile_commands.json_ to the top of the library.

## Vs Code setup
Open ST-LIB folder, and install ccls extension from the marketplace.
