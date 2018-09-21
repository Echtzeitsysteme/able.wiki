**Goal:** This tutorial is for the students of the C/C++ Lab at TU Darmstadt. In this tutorial you will install the ABLE app on an Android smartphone and connect it via Bluetooth Low Energy (BLE) to the evaluatoin board of the C/C++ Lab. 

# Prerequisites

1.  Download the ABLE APK [here](https://github.com/Echtzeitsysteme/able/releases/download/1.1/ABLE-1.1.apk) and install it on your Android smartphone. 
    * You may need to allow for installing external *apk* files (see [here](https://mobilsicher.de/schritt-fuer-schritt/apps-aus-apk-datei-installieren-android-2) for detailed instructions in German)
1.  Install and run the Cypress Serial Port Viewer from [here](http://www.cypress.com/documentation/software-and-drivers/serial-port-viewer-and-terminal).
1.  Connect BLE module to your microcontroller. 
1.  Open the Cpp Lab template in winIDEA (see `exercises/templates/`). 


# Introduction to UART

The Cpp Lab microcontroller uses a BLE module which is connected via a 10 pin connection to the microcontroller.
The data are exchanged between FM4 microcontroller and BLE module via the serial interface (UART).
In the following, you will implement a small application that shows all input 
You are going to implement a communication between the micrcontroller and your computer via UART USB. As a result your final program will print everything you write on your pc keyboard on the Cpp Lab board. 


# UART USB

Your PC is connected via USB to the FM4 microcontroller and the USB port of the FM4 microcontroller has the option to be controlled via UART.
The C/C++ Lab library provides you with two convenient functions to initialize and start the UART interface.
1. Include the header `lib\uart_usb.h` into the `main.c` file of your project.
2. After the usual invocation of `initBoard()`, insert an invocation of the function `UART_USB_Init()` to initialize the `UART0` port of the microcontroller, which is responsible for the connection to your PC.
3. Next, add a call to `UART_USB(void)`, which continuously displays all characters received via UART0.
Your code should look like this.
```
#include "init.h"
#include "uart_usb.h"


int main(){
  initBoard();

  UART_USB_Init();

  UART_USB();

  return 0;
}
```
4. Flash your code to the FM4 microcontroller.
5. Open the `Cypress Serial Port Viewer`, set the baud rate to `115200`, and click on the button `Disconnected`. If the connection was successful you should be able to write text in the Serial Port Viewer window and the see the same text on your PC screen and on the touchscreen LCD of the C/C++ board.

# Write to the BLE module via UART

In this part, your will set up the UART connection between the FM4 microcontroller and the BLE module.
The BLE module is connected to the multicon interface of the FM4 microcontroller.
To write data to the BLE module, you need to use `UART3` on the FM 4 microcontroller as follows. 

1. Start with a fresh `main` function.
2. Insert the usual invocation of `initBoard()` (header `init.h`).
3. Include the library `lib\uart_multicon.h` in your `main.c` and use the function `initUART3()` to initialize UART3.
4. With the function `void uartMulticonWrite(uint8_t data)`, you can send 8 bits to the BLE module.
Create a variable `uint8_t testData = 188;` and pass it to `uartMulticonWrite`. Your final code should look like this.
```
#include "init.h"
#include "uart_multicon.h"

int main(){
  initBoard();
  initUART3();
  uint8_t testData = 188;
  while(1) {
    uartMulticonWrite(testData);
  }
  return 0;
}
```
5. Compile your code and flash it on the microcontroller.

# Configure ABLE

1. Start the ABLE app on your smartphone and activate Bluetooth & location services.
2. Start the scan and wait for it to complete.
3. Connect to your microcontroller. It should have the name `Cppp #[ID]` (e.g., `CPPP #4`).
4. Now you should be able to read the value you have set in `testData` on your smartphone. If the value changes permanently inside the `while` loop, enable notifications in the app.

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

# Next steps

Based on your knowledge of the C/C++ evaluation board, you can now extend your current FM4 code, e.g., to send the current X and Y value of the joysticks or the X, Y, and Z value of the current touch point of the touchscreen LCD.