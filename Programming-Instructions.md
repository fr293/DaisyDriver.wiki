In order to program your DaisyDriver, first determine whether it has been programmed before.

This can be done by connecting the hardware module to a computer via USB and seeing if it is recognised as a USB device. If it is not recognised, then the module has not been programmed before and requires the bootloader to be loaded before the module can be programmed.


***


### Burning the bootloader:
1. Remove power to the module and disconnect it from any other devices.
1. Connect the module to a computer via a programmer. Many choices of programmer are available, and two suggestions are given below.
1. Open the Arduino IDE and go to the **_tools_** menu. From there, select your programmer from the **_programmer_** drop-down. Select the board as **_Arduino/Genuino Micro_** from the **_Boards_** menu and finish by selecting **_burn bootloader_**.
1. Successful programming is indicated by the Arduino IDE.

### Suggestions for programmers:
Whilst there are many programmers available for the Arduino ecosystem, two programmers are recommended in particular due to their ease of use and availability, respectively. 

1. The [Arduino ISP](https://store.arduino.cc/arduino-isp), a dedicated programmer which is useful for cases where boards are programmed regularly.
1. The [Arduino as ISP](https://www.arduino.cc/en/Tutorial/ArduinoISP), a method to use standard Arduino boards as programmers.


***


### Programming the Module:

Once the bootloader is programmed onto the module, the module should be connected directly to power and connected to a computer via USB. It will then be recognised as a USB device, which can be programmed via the Arduino IDE. 

Before the program can be uploaded, its libraries must be installed. Do this by moving the folder `Arduino-SerialCommand-Fergboard` into Arduino's **_libraries_** folder. Once this has been done, load the file `fergboard_2v2.ino` into the Arduino IDE and program the board by clicking the **_Upload_** icon. 