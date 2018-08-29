**Goal:** This tutorial is for the students of the C/C++-Lab at TU Darmstadt. In this tutorial you are going to install the ABLE app on a android smartphone and connect via Bluetooth Low Energy (BLE) to the Cpp Lab microcontroller. 

# Prerequisites

1.  Download the ABLE APK [here](https://github.com/Echtzeitsysteme/able/releases/download/v0.0.1/ABLE.apk) and install it on your Android smartphone. 
    * You may need to allow for installing external *apk* files (see [here](https://mobilsicher.de/schritt-fuer-schritt/apps-aus-apk-datei-installieren-android-2) for detailed instructions in German)
1.  Install and run the Cypress Serial Port Viewer from [here](http://www.cypress.com/documentation/software-and-drivers/serial-port-viewer-and-terminal).
1.  Connect BLE module to your microcontroller. 
1.  Open the Cpp Lab template in winIDEA. 


# Introduction to UART

The Cpp Lab microcontroller uses a BLE module which is connected via a 10 pin connection to the microcontroller. The data is exchange via the serial protocol UART. As a introduction to UART you are going to implement a simple on the Cpp Lab microcontroller. You are going to implement a communication between the micrcontroller and your computer via UART USB. As a result your final program will print everything you write on your pc keyboard on the Cpp Lab board. 


# UART USB

Your pc is connected via USB to the microcontroller and the USB port of the microcontroller has the option to be controlled via UART. The Cpp Lab library brings everything you will need to initialize the UART settings of the microcontroller. Import the `lib\uart_usb.h`lib into `main.c` of your project.

Call the method `UART_USB_Init()` to initialize the `UART0` port of the microcontroller, which is responsible for the connection to your pc. Next add the method `UART_USB(void)` to your `main()` method and flash your code on the microcontroller. 

Your code should look like this.

```
#include "init.h"
#include "blink.h"
#include "blinkrainbow.h"
#include "uart_usb.h"


int main(){
  initBoard();
  UART_USB_Init();

  return 0;
}
```

Open the `Cypress Serial Port Viewer` and set the baud rate to `115200` and click on the button `disconnected`. If the connection was successful you should be able to write on the terminal and the see your text on your pc screen and on the Cpp Lab board LCD.

# Write to the BLE module via UART

In this part your are going to set up the UART connection between the microcontroller and the BLE module. The BLE module is connected to the multicon interface of the microcontroller. To write data to the module you need to use `UART3` on the microcontroller. 

Import the library `lib\uart_multicon.h` in your `main.c` and use the method `initUART3()` to initialize the `UART3` functionality. With the method `void uartMulticonWrite(uint8_t data)` you can send 8 bits to the BLE module. Simply create a variable `uint8_t testData = 250;` and send it to the BLE module.

Your final code should look like this.

```
#include "init.h"
#include "blink.h"
#include "blinkrainbow.h"
#include "uart_usb.h"


int main(){
  initBoard();
  initUART3();
  uint8_t testData = 188;
  while(1u){
    uartMulticonWrite(testData);
  }
  return 0;
}
```

Compile your code and flash it on the microcontroller.

# Configure ABLE

Start the ABLE app on your smartphone and activate Bluetooth & location services. Next start the scan and connect to your microcontroller. It should have the name `Cppp Board ##`, where `##` stands for the number of your board. Now you should be able to read the value you have set in `testData` on your smartphone.

<table border="0">
<tr>
<td>
<img src="https://github.com/Echtzeitsysteme/able/blob/master/wiki/Cppp_ABLE_scan.png" height ="500px" />
</td>
<td>
<img src="https://github.com/Echtzeitsysteme/able/blob/master/wiki/Cppp_ABLE_settings.png" height ="500px" />
</td>
</tr>
</table>

# Further task

Use this basic tutorial and try to send continuously sensor data from the microcontroller via bluetooth to your smartphone.