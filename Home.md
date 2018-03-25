# Setup instructions
basic setup for ble  and android device:
## Cypress hardware(CY8CKIT-042-BLE-A) and android device setup
Requirements:  
CY8CKIT-042-BLE-A  
Android device which runs version 6.0 or higher  
Device which runs windows 7 or higher  

Assumption:  
Hardware and Software got no previous setup and is about to get it by this documentation from scratch.  

Goal:  
Set-up an environment for the programmer, which is fundamental and from which he can build further on.  

Step 1:  
To install any kind of software to the given CY8CKIT-042-BLE-A, from now on referred to as microcontroller, a IDE(Integrated development environment) is needed. Here we are going to use PSoC Creater.

For further information and a better understanding it is recommended visit the [Cypress](https://www.cypress.com) 
website and especially search for [CY8CKIT-042-BLE](http://www.cypress.com/documentation/development-kitsboards/cy8ckit-042-ble-bluetooth-low-energy-42-compliant-pioneer-kit).
Several documentation is provided, among those you will find [AN-91267](http://www.cypress.com/documentation/application-notes/an91267-getting-started-psoc-4-ble) and [AN-91162](http://www.cypress.com/documentation/application-notes/an91162-creating-ble-custom-profile).  
To use PSoC Creator and the microcontroller the following packages are needed to be installed:  
note: if you are not already registered, need to create a free account to download the metioned content.  
* [PSoC Creator](http://www.cypress.com/products/psoc-creator-integrated-design-environment-ide)
* [CySmart](http://www.cypress.com/documentation/software-and-drivers/cysmart-bluetooth-le-test-and-debug-tool?source=search&keywords=cysmart&cat=software_tools)
* [Peripheral driver library (PDL) 2.1.0](http://www.cypress.com/documentation/software-and-drivers/peripheral-driver-library-pdl)
* [CY8CKIT-042-BLE-Kit Only](http://www.cypress.com/files/cy8ckit-042-ble-kit-only-kit-design-files-documentation-examples)

* alternatively you can download [CY8CKIT-042-BLE-A Kit Setup](http://www.cypress.com/files/cy8ckit-042-ble-kit-setup-kit-design-files-psoc-creator-psoc-programmer-documentation-examples), keeping in mind that specific content needs to be updated.

If not otherwise necessary the latest version is recommended, missing software will be mentioned the latest while trying to install CY8CKIT-042-BLE-Kit. This concludes the installation of the mentioned IDE.

### Setting up given workspace in PSoC Creator and program it on the microcontroller 



