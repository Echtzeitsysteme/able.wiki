<img src="https://github.com/Echtzeitsysteme/able/blob/puria-dev/android/Application/src/main/res/drawable-hdpi/capled.png?raw=true" />

***

If you are using the [CY8CKIT-042-BLE-A](http://www.cypress.com/documentation/development-kitsboards/cy8ckit-042-ble-bluetooth-low-energy-42-compliant-pioneer-kit) you can use this tutorial to setup your pioneer kit to use the CapLED Activity shown in [this tutorial](). After a successful installation you can control the red LED on the platform and read your finger position on the capacitive sensor.  

## Importing PSoC code for the Cypress® CY8CKIT-042-BLE-A 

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

The workspace which we will use to program the microcontroller is part of this repository, as you can find it under the following directory **able/capsenseled** . The complete repository can be cloned, using the following command, while beeing in the directory where you want to store the content,  
or copied as a folder from github, as you enter the main page.   

`git clone https://github.com/Echtzeitsysteme/able.git`  

 
If the mentioned workspace is stored locally, you can start PSoC Creator.
To include it to the IDE navigate to **`File`**  select **`Open`** chose **`Project/Workspace`**.
A menu will appear where you can should select the directory where you stored the workspace.  For example **`.../myDirectory/capsenseled`**. The file you should select is named **`capsenseled.cywrk`**.  
This steps will open the prepared workspace. For further information you should consider [this tutorial](http://www.cypress.com/products/psoc-4-ble-bluetooth-smart) .

While the workspace starts for the first time you can plug in the microcontroller via usb to your computer.
If everything is installed you should click on **program** button which is available on the top menu as an icon, or as an alternative use the hotkey **`Ctrl + F5`** . The logs from the IDE will end with:  
**`Device 'Devicename' was successfully programmed at "date" "time"`** .

The behavior from the microcontroller should have changed to a blinking blue led, which represents the advertising mode. This concludes the setup of the microcontroller, further on we will install an environment to install the framework and work through given examples to get used to this.   



## Android Studio setup and importing the framework 
First step is to install java se jdk from the official oracle [webpage.](http://www.oracle.com/technetwork/java/javase/overview/index.html)  
Choose your operating system, supported are windows, linux and macOS.  
After installing Java download and install [Android Studio](https://developer.android.com/studio/index.html#downloads) .  
For a specific step by step explanation consider [this](https://developer.android.com/studio/install.html) .  

After a successful installation we will import the framework we will work from here on.
To get the content follow the steps mentioned earlier considering receiving this repository.
### Import existing project to android studio  
Start Android Studio and select ** Open an existing Android Studio project**,  
you will be prompted to navigate to the directory.  
Referring to the earlier example this could be `.../myAndroidStudioWorkspace/able/android`
Follow the instructions receiving from the IDE considering setup,  consider the initialization might take time:  
**Configuration of mobile device:** To be able to install software to your device from the IDE you need to active the developer mode,  
refer to [this](https://developer.android.com/studio/debug/dev-options.html) .    
**Error:** Failed to find Build Tools revision 26.0.1 -> Install Build Tools ... and sync project  
**Android Gradle Plugin Update Recommended**:...-> Don't remind me again for this project.
**Installation on device** As long as the installation was successful so far you can deploy that imported project to your device via **Run** -> **Debug Application** and choosing your device which should be connected and set up to developer mode, mentioned earlier. If the device is not listed please refer to the reference. 
This concludes the initial setup for Android Studio. Next step will be an explanation how to switch from a generic sight of view to a specific and vice versa.    
 
## What should I edit to get my specific device connected:
###Assumption: We have an fully operating device, which posses a bluetooth 4.0 or higher module and  
we are given UUIDs we want to work with.  
This part of the documentation will explain which parts of the framework needed to be extended  
and/or customized to create a device specific behavior considering the given application.  
Explanation will be covered by the microcontroller as reference hardware and software we explained before.  
Therefore we know all UUIDs and the configuration.  
The central class from which every other class is build up is the DeviceScanActivity class. 
Particularly here is explained how the activity call is made, meaning if a generic or specific behavior is intended.  
This is taken care of in the **gattServicesDiscovered** method, which will be explained soon,  
the generic behavior one can enable or disable by (un)commenting the **if(checkForKnownServices()){...}** statement.   
If you wish to enter the generic activity for a given device it is important that this statement does not get true.  
Try this by commenting the statement and therefore entering the generic activity(**DeviceControlActivity**),   
vice versa to get back to the specific activity(**CapLedActivity**).  
The aim is to understand what was necessary to create this and how this can be modified.
Keep in mind if you have got your activity set up, you need to enable the **if(checkForKnownServices()){...}** statement and edit the method **checkForKnownServices()** with the UUID you want to check for.  
   

To create such an behavior from scratch one can start by creating an interface where the known UUIDs are getting stored.  
Please take a look at the **CapLedConstants**-interface which contains the given UUIDs for the microcontroller.  

### Creating an own activity
Now that we can access the given UUIDs through the interface we created, we can create an activity class.
**Important:** The newly created activity class has to implement the **BLEServiceListener-interface**, this ensures that every case, which considers bluetooth connection, is handled by this activity.  
What purpose does this have?  
By looking at the **BLEServiceListener-interface** one can see that it contains four method stubs.  
**gattConnected()**  
**gattDisconnected()**  
**gattServiceDiscovered()**  
**dataAvailable(Intent intent)**


To understand what they are for and when they got called you should take a look at the BLEBroadcastReceiver class.
This class is responsible to listen and call if any kind of event happened. 
At the bottom of the class you can find the current state, it listens for the following events:  
**ACTION_GATT_CONNECTED**  
**ACTION_GATT_DISCONNECTED**  
**ACTION_GATT_SERVICE_DISCOVERED**  
**ACTION_DATA_AVAILABLE**
If you want to add further elements please see this [reference].(https://developer.android.com/reference/android/content/IntentFilter.html)    
Basically you need to look up which event triggers which keyword and add those to the existing list.  
Additionally one needs to edit the **onReceive(Context context, Intent intent)** method gets called if one of those event happen.  

Because of the concept which android uses for activities you can look [here](https://developer.android.com/guide/components/activities/activity-lifecycle.html)  to see when and why methods like **onCreate(), onPause()...** get called.  
Taking the **CapLedActivity** class as reference you can see that in the beginning most of the attributes consider visible elements like buttons, switches, labels etc.  
Later on the **onCreate()** method is overriden. There those visible elements are set or their initial attributes used for example initial values(name, adress) which got passed during the activity call.  
    
**onResume()** This method is important as it registers the filter which was mentioned before. Without (un-)registration the class will not receive any kind of information from the events and their calls.  
For your first activity you can **copy paste** this method as it is to every new activity without modification.  
This is also for the following methods valid **onPause()** and **onDestroy()**.  

**onCreateOptionsMenu** is something which is very useful as it sets the correct visible item if a connection to the gatt is established or not. Nevertheless it is not necessary.  


**onOptionsItemSelected()** goes with the method mentioned before, but actually establishes or destroys the connection to the Gatt-Server which is running at the hardware. Recommended is to keep it as it is and change it if the concept is understood.

**writeLedCharacteristic()** actually passes a certain value, which is decided during the method, by setting it to the Characteristig(mLedCharacteristic) and lets it write to the connected device through the BLuetoohLeService. Always working with a created Characteristic object.

**readLedCharacteristic()** works similar to the method above but the other way around. The BluetoothLeService is used to read a specific value, by passing the requested Characteristic.

**writeCapSenseNotification()** if a Descriptor is available you can assign for notifications via the setCharacteristicNotification method. 


Finally we get to those methods we need to be implemented because of the **BLEServiceListener-interface**.  
**gattConnected()** If a connection to the Gatt-Server is established here a visible object changes for the user.

**gattDisconnected()** If a connection to the Gatt-Server is aborted here visible objects changes for the user.

**gattServicesDiscovered()** This method is very important as it assign the attributes from the class to the correct corresponding attributes from the device. Especially by using  
**mLedCharacteristic = mService.getCharacteristic(CapLedConstants.CAPLED_LED_CHARACTERISTIC_UUID);  
  mCapsenseCharacteristic = mService.getCharacteristic(CapLedConstants.CAPLED_CAP_CHARACTERISTIC_UUID);**  

Similar with the descriptor. 

**dataAvailable(Intent intent)** As soon as data is available from the Server this method gets called.  
Considering the origin by casting it to a string it gets differently handled.  


You will need to adjust at least those four last methods if you want to use another UUIDs and or other datatypes.  


 



 



  

