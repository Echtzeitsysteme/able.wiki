**Goal:** This tutorial is for the students of the C/C++-Lab at TU Darmstadt. In this tutorial you are going to install the ABLE app on a android smartphone and connect via Bluetooth Low Energy (BLE) to the Cpp Lab microcontroller. 

# Prerequisites

1.  Download the ABLE APK [here](#) and install it on your Android smartphone. 
1.  Open the Cpp Lab template in winIDEA. 


# Introduction to UART

The Cpp Lab microcontroller uses a BLE module which is connected via a 10 pin connection to the microcontroller. The data is exchange via the serial protocol UART. As a introduction to UART you are going to implement a simple on the Cpp Lab microcontroller. You are going to implement a communication between the micrcontroller and your computer via UART USB. As a result your final program will print everything you write on your pc keyboard on the Cpp Lab board. 

# UART USB

Your pc is connected via USB to the microcontroller and the USB port of the microcontroller has the option to be controlled via UART. The Cpp Lab library brings everything you will need to initialize the UART settings of the microcontroller. Import the `lib\uart_usb.h`lib into `main.c` of your project.
