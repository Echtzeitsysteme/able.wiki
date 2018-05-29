<img src="https://github.com/Echtzeitsysteme/able/blob/puria-dev/android/Application/src/main/res/drawable-hdpi/capled.png?raw=true" />

***

# Motivation
If you are using the [CY8CKIT-042-BLE-A](http://www.cypress.com/documentation/development-kitsboards/cy8ckit-042-ble-bluetooth-low-energy-42-compliant-pioneer-kit) you can use this tutorial to setup your pioneer kit to use the CapLED Activity shown in [this tutorial](). After a successful installation you can control the red LED on the platform and read your finger position on the capacitive sensor.  

# Importing PSoC code for the Cypress® CY8CKIT-042-BLE-A 

### Goal  
Set-up the PSoC software for the pioneer-kit hardware matching the CapLEDActivity, which is shown in [this tutorial]().  

### Requirements  
* CY8CKIT-042-BLE-A  
* Android device which runs version **Android 6.0** or higher  
* Device which runs **Windows 7** or higher  

### Assumption 
Hardware and Software got no previous setup and is about to get it by this documentation from scratch.  
 

### PSoC Creator 
To install any kind of software to the given CY8CKIT-042-BLE-A, from now on referred to as microcontroller, a IDE(Integrated development environment) is needed. Here we are going to use PSoC Creater.

For further information and a better understanding it is recommended visit the [Cypress](https://www.cypress.com) 
website and especially search for [CY8CKIT-042-BLE](http://www.cypress.com/documentation/development-kitsboards/cy8ckit-042-ble-bluetooth-low-energy-42-compliant-pioneer-kit).
Several documentation is provided, among those you will find [AN-91267](http://www.cypress.com/documentation/application-notes/an91267-getting-started-psoc-4-ble) and [AN-91162](http://www.cypress.com/documentation/application-notes/an91162-creating-ble-custom-profile).  
To use PSoC Creator and the microcontroller the following packages are needed to be installed:  
note: if you are not already registered, need to create a free account to download the mentioned content.  
* [PSoC Creator](http://www.cypress.com/products/psoc-creator-integrated-design-environment-ide)
* [CySmart](http://www.cypress.com/documentation/software-and-drivers/cysmart-bluetooth-le-test-and-debug-tool?source=search&keywords=cysmart&cat=software_tools)
* [Peripheral driver library (PDL) 2.1.0](http://www.cypress.com/documentation/software-and-drivers/peripheral-driver-library-pdl)
* [CY8CKIT-042-BLE-Kit Only](http://www.cypress.com/files/cy8ckit-042-ble-kit-only-kit-design-files-documentation-examples)

* alternatively you can download [CY8CKIT-042-BLE-A Kit Setup](http://www.cypress.com/files/cy8ckit-042-ble-kit-setup-kit-design-files-psoc-creator-psoc-programmer-documentation-examples), keeping in mind that specific content needs to be updated.

If not otherwise necessary the latest version is recommended, missing software will be mentioned the latest while trying to install CY8CKIT-042-BLE-Kit. This concludes the installation of the mentioned IDE.

### Setting up given workspace in PSoC Creator and program it on the microcontroller 

The workspace which we will use to program the microcontroller is part of this repository, as you can find it under the following directory `able/capsenseled` . The complete repository can be cloned, using the following command, while beeing in the directory where you want to store the content,  
or copied as a folder from github, as you enter the main page.   

`git clone https://github.com/Echtzeitsysteme/able.git`  

 
If the mentioned workspace is stored locally, you can start PSoC Creator.
To include it to the IDE navigate to `File`  select `Open` chose `Project/Workspace`.
A menu will appear where you can should select the directory where you stored the workspace.  For example `.../myDirectory/capsenseled`. The file you should select is named `capsenseled.cywrk`.  
This steps will open the prepared workspace. For further information you should consider [this tutorial](http://www.cypress.com/products/psoc-4-ble-bluetooth-smart) .

While the workspace starts for the first time you can plug in the microcontroller via usb to your computer.
If everything is installed you should click on `program button`, which is available on the top menu as an icon, or as an alternative use the hotkey `Ctrl + F5` . The logs from the IDE will end with:  

`Device 'Devicename' was successfully programmed at "date" "time"`

The behavior from the microcontroller should have changed to a blinking blue led, which represents the advertising mode. This concludes the setup of the microcontroller, further on we will install an environment to install the framework and work through given examples to get used to this.   



## Android Studio setup and importing the framework 
First step is to install java se jdk from the official oracle [webpage.](http://www.oracle.com/technetwork/java/javase/overview/index.html)  
Choose your operating system, supported are windows, linux and macOS.  
After installing Java download and install [Android Studio](https://developer.android.com/studio/index.html#downloads) .  
For a specific step by step explanation consider [this](https://developer.android.com/studio/install.html) .  

After a successful installation we will import the framework we will work from here on.
To get the content follow the steps mentioned earlier considering receiving this repository.
### Import existing project to android studio  
Start Android Studio and select `Open an existing Android Studio project`,  
you will be prompted to navigate to the directory.  
Referring to the earlier example this could be `.../myAndroidStudioWorkspace/able/android`
Follow the instructions receiving from the IDE considering setup,  consider the initialization might take time:  
**Configuration of mobile device:** To be able to install software to your device from the IDE you need to active the developer mode,  
refer to [this](https://developer.android.com/studio/debug/dev-options.html) .    
**Error:** Failed to find Build Tools revision 26.0.1 -> Install Build Tools ... and sync project  
**Android Gradle Plugin Update Recommended**:...-> Don't remind me again for this project.
**Installation on device** As long as the installation was successful so far you can deploy that imported project to your device via `Run -> Debug Application` and choosing your device which should be connected and set up to developer mode, mentioned earlier. If the device is not listed please refer to the reference. 
This concludes the initial setup for Android Studio. Next step will be an explanation how to switch from a generic sight of view to a specific and vice versa.   

# ServiceRegistry

For the CapLED example please add the following `UUID` to the `ServiceRegistry` constructor inside the ABLE framework.

```
registeredServices.put(UUID.fromString("00000000-0000-1000-8000-00805f9b34f0"), CapLEDActivity.class);
```

# How do I import the ABLE Android Framework?
If you started with this tutorial please [read here](https://github.com/Echtzeitsysteme/able/wiki/II.-Tutorial) our detailed instruction about the import of the android code to Android Studio. 