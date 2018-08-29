<img src="http://www.cypress.com/sites/default/files/CY8CKIT-042-BLE_Kit_Contents_V2.jpg" /> Copyright: Cypress® Semiconductor Corp.

***

# Motivation
If you are using the [CY8CKIT-042-BLE-A](http://www.cypress.com/documentation/development-kitsboards/cy8ckit-042-ble-bluetooth-low-energy-42-compliant-pioneer-kit) you can use this tutorial to setup your pioneer kit to use the CapLED Activity shown in [this tutorial](). After a successful installation you can control the red LED on the platform and read your finger position on the capacitive sensor.  

# Importing PSoC code for the Cypress® CY8CKIT-042-BLE-A 

### Goal  
Set-up the PSoC software for the pioneer-kit hardware matching the `CapLEDActivity`, which is shown in [this tutorial](https://github.com/Echtzeitsysteme/able/wiki/I.-Tutorial).  

### Requirements  
* CY8CKIT-042-BLE-A  
* Android device which runs version **Android 6.0** or higher  
* Device which runs **Windows 7** or higher  

### Assumption 
Hardware and Software got no previous setup and is about to get it by this documentation from scratch.  
 

### PSoC Creator 
To install any kind of software to the given CY8CKIT-042-BLE-A, from now on referred to as BLE module, an IDE (Integrated development environment) is needed.
We will use PSoC Creater.

For further information and a better understanding it is recommended visit the [Cypress](https://www.cypress.com) 
website and especially search for [CY8CKIT-042-BLE](http://www.cypress.com/documentation/development-kitsboards/cy8ckit-042-ble-bluetooth-low-energy-42-compliant-pioneer-kit).
There, you will find additional information, e.g., [AN-91267](http://www.cypress.com/documentation/application-notes/an91267-getting-started-psoc-4-ble) and [AN-91162](http://www.cypress.com/documentation/application-notes/an91162-creating-ble-custom-profile).  
To use PSoC Creator and the BLE module, the following packages are needed to be installed:  
* Note: if you are not already registered, need to create a free account to download the mentioned content.  
* [PSoC Creator](http://www.cypress.com/products/psoc-creator-integrated-design-environment-ide)
* [CySmart](http://www.cypress.com/documentation/software-and-drivers/cysmart-bluetooth-le-test-and-debug-tool?source=search&keywords=cysmart&cat=software_tools)
* [Peripheral driver library (PDL) 2.1.0](http://www.cypress.com/documentation/software-and-drivers/peripheral-driver-library-pdl)
* [CY8CKIT-042-BLE-Kit Only](http://www.cypress.com/files/cy8ckit-042-ble-kit-only-kit-design-files-documentation-examples)

### Setting up given workspace in PSoC Creator and program it on the BLE module

1. You find a preconfigured PSoC Creator workspace in the ABLE repository under the `psoc` directory.
2. Use the following command for cloning the repository: `git clone https://github.com/Echtzeitsysteme/able.git`.
3. Now, start PSoC Creator.
4. Open the ABLE PSoC project by selecting `File -> Open -> Project/Workspace`.
5. Select the `cywrk` file in the `psoc` directory of the cloned Git repository.
6. The Workspace Explorer on the left-hand side shows two projects: *capsenseled* and *multicon_ble*.
7. Choose the project that corresponds to your current target device as by right-clicking and selecting `Set as Active Project`. The selected project should now be highlighted in bold.
8. Now build the PSoC image as follows: `Build -> Build multic_ble`. In the Output view, the compilation process should terminate with the message *Build succeeded*.
9. Setup the connection to the BLE module
   * For the Multicon BLE module, proceed as follows: Connect the multicon adapter of the MiniProg device with the 2x5 pin adapter of the Multicon BLE module such that the flat ribbon cable points toward the inside of the Multicon BLE module. Connect the Multicon BLE module with the power supply, e.g., by attaching it to the multicon adapter of the C/C++ lab evaluation board (the Multicon BLE module must point toward the inside of the evaluation board). Finally, connect the CPPP evaluation board and the MiniProg device to USB ports of your PC.
<table border="0">
<tr align="center" style="height: 100px;">
<img src="https://github.com/Echtzeitsysteme/able/blob/master/wiki/BLE-Modul-FM4.JPG" height="500px"/>
</tr>
</table>
<table border="0">
<tr align="center" style="height: 100px;">
<img src="https://github.com/Echtzeitsysteme/able/blob/master/wiki/BLE-Modul.png" height="450px"/>
</tr>
</table>
10. Flash the built image to the BLE module as follows: `Debug -> Program`. The Output view should show a message similar to the following one: `Device ... was successfully programmed at ...` and the LED of the BLE module should start blinking, which indidcates that the BLE interface is in advertising mode. 

This concludes the setup of the BLE module, further on we will install an environment to install the framework and work through given examples to get used to this.   

## Changing the device name
If you want to change the name that the BLE module uses during advertising, proceed as follows.
1. In the Workspace Explorer view, open the file `TopDesign.cysch`.
2. Double-click the BLE module shown in the editor.
3. Navigate to the tab `GAP settings` and adjust the `Device Name` field.
   * For the C/C++ lab, we use the naming convention `CPPP #[ID]`.
4. Confirm with `OK` and save the file with `Ctrl + S`.
4. Build and flash as described above.

# ServiceRegistry
To set the ServiceRegistry with your `UUID` please read [this tutorial](https://github.com/Echtzeitsysteme/able/wiki/I.-Tutorial#service-registry). 

# How do I import the ABLE Android Framework?
If you started with this tutorial please [read here](https://github.com/Echtzeitsysteme/able/wiki/I.-Tutorial) our detailed instruction about the import of the android code to Android Studio. 