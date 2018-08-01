1. [Prerequisites](https://github.com/Echtzeitsysteme/able/wiki/I.-Tutorial#prerequisites)
1. [Create an user-defined activity](https://github.com/Echtzeitsysteme/able/wiki/I.-Tutorial#creating-an-activity)1. [Prerequisites](https://github.com/Echtzeitsysteme/able/wiki/I.-Tutorial#prerequisites)
1. [Create an user-defined activity](https://github.com/Echtzeitsysteme/able/wiki/I.-Tutorial#creating-an-activity)
1. [Creating UI elements](https://github.com/Echtzeitsysteme/able/wiki/I.-Tutorial#creating-ui-elements)
1. [CapLEDActivity](https://github.com/Echtzeitsysteme/able/wiki/I.-Tutorial#capledactivity)
1. [Manifest](https://github.com/Echtzeitsysteme/able/wiki/I.-Tutorial#manifest)
1. [CapLEDViewTab](https://github.com/Echtzeitsysteme/able/wiki/I.-Tutorial#capledviewtab)
1. [CapLEDSettingsTab](https://github.com/Echtzeitsysteme/able/wiki/I.-Tutorial#capledsettingstab)
1. [Register at Service Registry](https://github.com/Echtzeitsysteme/able/wiki/I.-Tutorial#register-at-service-registry)
1. [Connect to BLE](https://github.com/Echtzeitsysteme/able/wiki/I.-Tutorial#connect-to-ble)

#  Motivation
This step-by-step is for users that want to learn quickly the usage of the ABLE framework.
Therefore, an example with an IoT device is used to describe how to add your own device to the framework.
We will use a platform of the company Cypress® with a capacitive touch sensor and a RGB LED for this tutorial.

The ABLE app starts with a start screen, where you can scan BLE devices in your radius. You can connect to BLE devices and read their services and characteristics by default. For this view you need no additional coding.
If you want to build up your own custom control page, then you can register your service `UUID` in ABLE.
By clicking your own device, which you will have registered in ABLE, you will be redirected to your control page.
In this example you will develop a custom page, where you can toggle a RGB led and read sensor data from a capacitive sensor.

<table border="0">
<tr>
<td>
<img src="https://raw.githubusercontent.com/Echtzeitsysteme/able/master/android/screenshots/ABLE1.png" height ="500px" />
</td>
<td>
<img src="https://github.com/Echtzeitsysteme/able/blob/puria-dev/wiki/able_scan.png" height ="500px" />
</td>
</tr>
</table>

# Prerequisites
Before you start this tutorial make sure, that you have installed the following softwares.
* JDK 8: [Download](http://www.oracle.com/technetwork/java/javase/overview/index.html)
* Android Studio: [Download](https://developer.android.com/studio/#downloads) | [Installation tutorial](https://developer.android.com/studio/install)
  * Android SDK 26 & Android Build Tools v26
* ABLE framework: [Download](https://github.com/Echtzeitsysteme/able/archive/master.zip)

# Importing the framework
As a first step import the framework from the folder `able-master/android` inside the Able archive and start Android Studio. Select in Android Studio `Open an existing Android Studio project` you will be prompted to navigate to the project directory. Choose `able-master/android` if you downloaded the archive. Follow the instructions receiving from the IDE considering setup, the initialization might take time.

### Android Gradle Plugin Update Recommended
Android Studio will ask you to update Grade, but don't update your gradle plugin and choose `Don't remind me again for this project`.

<table border="0">
<tr align="center" style="height: 100px;">
<img src="https://github.com/Echtzeitsysteme/able/blob/puria-dev/wiki/DontRemindMe.png" height="200px"/>
</tr>
</table>

### Developer mode on smartphone
Activate the developer mode on your phone to install Able on your device.  [Here](https://developer.android.com/studio/debug/dev-options) is shown how you can activate the developer mode in Android.

### Installation on device
Connect your device to your computer and ensure that your android device is in developer mode. You can deploy that imported project to your device via `Run -> Debug Application` and choosing your device. On the home screen of the ABLE app activate location permissions and bluetooth. Then you can test the BLE scan and connect to a BLE device to read its services and characteristics. This concludes the initial setup for Android Studio.
Next step will introduce how you can build your own activity to observe and control your BLE hardware.

# Creating an Activity
### Why do I need an Activity?

<table border="0">
<tr>
<td>
<img src="https://github.com/Echtzeitsysteme/able/blob/puria-dev/wiki/big_picture.png" width ="100%" />
</td>
</tr>
</table>

After the scanning process in the ABLE app you can choose between the devices that are found. To have a specific control page for your device, you have to create your own activity.
### Package creation
Use the navigator on the left side of Android Studio and go to the folder `Application/Java/de.tu.darmstadt.es` and Right-click `new package` with actually a name of your choice. In this case we use `capled` for our example. In the package create the classes `CapLEDActivity`,`CapLEDViewTab`, `CapLEDSettingsTab`, `CapLEDServiceRegistryUpdater` and the interface `CapLEDConstants`.

<table border="0">
<tr align="center" style="height: 100px;">
<img src="https://github.com/Echtzeitsysteme/able/blob/puria-dev/wiki/new_package.png" height="200px"/>
</tr>
</table>

### Creating UI elements

To separate the frontend and backend you will use the concept of [fragments](https://developer.android.com/guide/components/fragments) in Android. In combination with [PageViewer](https://developer.android.com/training/animation/screen-slide) you will build a UI, that will have a `VIEW` section and a `SETTINGS` section.
In `VIEW` you will implement a toggle for the LED and a progress bar to display the status of the capacitive sensor.
In `SETTINGS` you will implement a toggle that will activate notifications for new capacitive sensor values and button to disconnect the connection.


The result should look like this:
<table>
<tr>
<td>
<img src="https://github.com/Echtzeitsysteme/able/blob/puria-dev/wiki/capled_view.png" height="500px" />
</td>
<td>
<img src="https://github.com/Echtzeitsysteme/able/blob/puria-dev/wiki/capled_settings.png" height="500px" />
</td>
<tr/>
</table>

Next you are going to create 3 XML files for the CapLED UI. In `Android Studio` go to `File > New > XML > Layout XML File`.
Create the following files: `capled_activity.xml`, `capled_tab_settings.xml` and `capled_tab_view.xml`.
Open `capled_activity.xml` and insert the following code inside `capled_activity.xml`.

```
<?xml version="1.0" encoding="utf-8"?>
<android.support.v4.view.ViewPager xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:tools="http://schemas.android.com/tools"
    android:id="@+id/CapLEDTab"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    tools:context="de.tudarmstadt.es.capled.CapLEDActivity" />
```

This is a basic android definition of a ViewPage element, which you will need to create applications with tabs.
Now you are going to define the elements of the `VIEW` tab and the `SETTINGS` tab.
Android layouts are described as XML files and build up from basic elements. For the CapLED example the following layout elements will be interesting for you:
* `TextView` is used to print `String` objects on the UI.
* `ImageView` is used to include images to the UI.
* `LinearLayout` is used to group UI elements horizontally or vertically.
* `Switch` is a switch button which you can toggle to set a boolean.
* `Button` is a clickable button, whose behaviour you can program.
* `ProgressBar` is a UI elements, which you can use to display the capacitive sensor touch position.

XML is a hierarchical language, you can define children elements by adding children elements inside the borders of a element. The beginning of a XML element is defined by `<elementName>` and the end by `</elementName>`. Open `capled_tab_view.xml` and rebuild the following simplified structure:
```
<LinearLayout> <!-- group element for all vertical elements  -->
    <ImageView> <!-- CapLED welcome image -->
    </ImageView>
    <TextView> <!-- CapLED welcome text -->
    </TextView>
    <Switch> <!-- Red LED switch -->
    </Switch>
    <TextView>
    </TextVie>
</LinearLayout>
```
Use the GUI tools of Android Studio and create the UI of the view tab. In the following picture the important tools of Android Studio are marked in green and orange. The palette (green) offers you the UI elements, which you insert into the component tree (orange).

<table>
<tr>
<td>
<img src="https://github.com/Echtzeitsysteme/able/blob/puria-dev/wiki/tab_view.png" width="100%" />
</td>
<tr/>
</table>

You can define text attributes of UI elements by `android:text="Your Text here"`. For a better structure you should use the predefined `strings.xml` in `Application/res/values` and define a constant for your string.
In this XML-file a string can be defined for example by this code:

```
<string name="disconnected">Disconnected</string>
```

Your final `capled_tab_view.xml` should look like this:

```
<LinearLayout xmlns:android="http://schemas.android.com/apk/res/android"
xmlns:app="http://schemas.android.com/apk/res-auto"
android:layout_width="match_parent"
android:layout_height="wrap_content"
android:fontFamily="sans-serif-condensed"
android:orientation="vertical"
android:switchTextAppearance="@style/TextAppearance.AppCompat.Light.SearchResult.Subtitle"
android:scrollbars="vertical">
    <ImageView
        android:layout_width="fill_parent"
        android:layout_height="70dp"
        android:layout_marginBottom="0dp"
        android:layout_marginLeft="50dp"
        android:layout_marginRight="50dp"
        android:layout_marginTop="30dp"
        android:src="@drawable/capled" />

    <TextView
        android:id="@+id/textView2"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:layout_marginTop="15dp"
        android:layout_marginBottom="15dp"
        android:fontFamily="sans-serif-condensed"
        android:paddingLeft="15dp"
        android:paddingRight="15dp"
        android:paddingTop="15dp"
        android:text="@string/capledWelcome"
        android:textSize="18sp" />

    <Switch
        android:id="@+id/led_switch"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:layout_marginBottom="15dp"
        android:layout_marginLeft="15dp"
        android:layout_marginRight="15dp"
        android:layout_marginTop="15dp"
        android:fontFamily="sans-serif-condensed"
        android:switchTextAppearance="@style/TextAppearance.AppCompat.Light.SearchResult.Subtitle"
        android:text="@string/RedLED"
        android:textOff="OFF"
        android:textOn="ON"
        android:textSize="20sp"
        android:textStyle="bold" />

    <TextView
        android:id="@+id/capsense_status"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:layout_marginTop="15dp"
        android:fontFamily="sans-serif-condensed"
        android:paddingLeft="15dp"
        android:paddingRight="15dp"
        android:layout_marginBottom="10dp"
        android:paddingTop="0dp"
        android:text="@string/capSenseHeader"
        android:textColor="#000"
        android:textSize="20sp"
        android:textStyle="bold" />

    <ProgressBar
        android:id="@+id/capledProgressBar"
        style="@android:style/Widget.ProgressBar.Horizontal"
        android:layout_width="match_parent"
        android:layout_height="46dp"
        android:layout_marginLeft="15dp"
        android:layout_marginRight="15dp"
        android:max="100" />

    <LinearLayout
        android:layout_width="match_parent"
        android:layout_height="match_parent"
        android:layout_marginLeft="15dp"
        android:layout_marginRight="15dp"
        android:layout_marginTop="15dp"
        android:orientation="horizontal">

        <TextView
            android:layout_width="wrap_content"
            android:layout_height="wrap_content"
            android:text="@string/capSenseValue"
            android:textSize="18sp" />

        <TextView
            android:id="@+id/capSenseValue"
            android:layout_width="match_parent"
            android:layout_height="wrap_content"
            android:layout_marginBottom="20dp"
            android:layout_marginLeft="10dp"
            android:text="@string/no_data"
            android:textAlignment="textEnd"
            android:textSize="18sp" />
    </LinearLayout>

</LinearLayout>
```
Open `capled_tab_settings.xml` and create a component tree like on the next image.
<table>
<tr>
<td>
<img src="https://github.com/Echtzeitsysteme/able/blob/puria-dev/wiki/tab_settings.png" width="100%" />
</td>
<tr/>
</table>

Your final `capled_tab_settings.xml` should look like this:
```
<LinearLayout xmlns:android="http://schemas.android.com/apk/res/android"
xmlns:app="http://schemas.android.com/apk/res-auto"
android:layout_width="match_parent"
android:layout_height="wrap_content"
android:fontFamily="sans-serif-condensed"
android:orientation="vertical"
android:switchTextAppearance="@style/TextAppearance.AppCompat.Light.SearchResult.Subtitle"
android:scrollbars="vertical">

<TextView
    android:id="@+id/textView2"
    android:layout_width="match_parent"
    android:layout_height="wrap_content"
    android:layout_marginTop="15dp"
    android:layout_marginBottom="15dp"
    android:fontFamily="sans-serif-condensed"
    android:paddingLeft="15dp"
    android:paddingRight="15dp"
    android:paddingTop="15dp"
    android:text="@string/capledWelcomeSettings"
    android:textSize="18sp" />


<LinearLayout
    android:layout_width="match_parent"
    android:layout_height="wrap_content"
    android:orientation="horizontal"
    android:layout_marginTop="5dp"
    android:layout_marginLeft="15dp"
    android:layout_marginRight="15dp">

    <TextView
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:fontFamily="sans-serif-condensed"
        android:switchTextAppearance="@style/TextAppearance.AppCompat.Light.SearchResult.Subtitle"
        android:text="@string/label_device_address"
        android:textSize="18sp" />

    <TextView
        android:id="@+id/device_address"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:fontFamily="sans-serif-condensed"
        android:switchTextAppearance="@style/TextAppearance.AppCompat.Light.SearchResult.Subtitle"
        android:textSize="18sp"
        android:layout_marginLeft="10dp"/>
</LinearLayout>

<LinearLayout
    android:layout_width="match_parent"
    android:layout_height="wrap_content"
    android:orientation="horizontal"
    android:layout_marginLeft="15dp"
    android:layout_marginRight="15dp">

    <TextView
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:fontFamily="sans-serif-condensed"
        android:switchTextAppearance="@style/TextAppearance.AppCompat.Light.SearchResult.Subtitle"
        android:text="@string/label_state"
        android:textSize="18sp" />


    <TextView
        android:id="@+id/connection_state"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:text="@string/disconnected"
        android:textAlignment="textEnd"
        android:textSize="18sp"
        android:layout_marginLeft="10dp"/>
</LinearLayout>

<LinearLayout
    android:layout_width="match_parent"
    android:layout_height="wrap_content"
    android:orientation="horizontal"
    android:layout_marginLeft="15dp"
    android:layout_marginRight="15dp">

    <TextView
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:text="@string/label_data"
        android:textSize="18sp" />

    <TextView
        android:id="@+id/data_value"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:text="@string/no_data"
        android:textAlignment="textEnd"
        android:textSize="18sp"
        android:layout_marginLeft="10dp"
        android:layout_marginBottom="20dp"/>
</LinearLayout>

    <Switch
    android:id="@+id/capsense_switch"
    android:layout_width="match_parent"
    android:layout_height="wrap_content"
    android:layout_marginBottom="15dp"
    android:layout_marginLeft="15dp"
    android:layout_marginRight="15dp"
    android:layout_marginTop="15dp"
    android:fontFamily="sans-serif-condensed"
    android:switchTextAppearance="@style/TextAppearance.AppCompat.Light.SearchResult.Subtitle"
    android:text="@string/Notify"
    android:textSize="20sp"
    android:textStyle="bold"
    android:textOff="OFF"
    android:textOn="ON"/>

    <Button
        android:id="@+id/capledConnect"
        style="@android:style/Widget.Holo.Button"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:layout_marginBottom="15dp"
        android:layout_marginLeft="15dp"
        android:layout_marginRight="15dp"
        android:layout_marginTop="30dp"
        android:fontFamily="sans-serif-condensed"
        android:text="@string/menu_connect"
        android:textStyle="bold" />
</LinearLayout>
```

### CapLedConstants
In `CapLEDConstants` we save the `UUIDs` of our BLE connection as variables.

```
    UUID CAPLED_SERVICE_UUID = UUID.fromString("00000000-0000-1000-8000-00805f9b34f0");
    UUID CAPLED_LED_CHARACTERISTIC_UUID = UUID.fromString("00000000-0000-1000-8000-00805f9b34f1");
    UUID CAPLED_CAP_CHARACTERISTIC_UUID = UUID.fromString("00000000-0000-1000-8000-00805f9b34f2");
    UUID CAPLED_CAP_NOTIFICATION = UUID.fromString("00002902-0000-1000-8000-00805f9b34fb");
```
* `CAPLED_SERVICE_UUID`: We need a unique `UUID` which helps us to separate our CapLED service from other service found in the BLE scan of ABLE. Furthermore you add this `UUID` later in this tutorial to the `ServiceRegistry`.
* `CAPLED_LED_CHARACTERISTIC_UUID`: `UUID` of the LED characteristic of the CapLED service
* `CAPLED_CAP_CHARACTERISTIC_UUID`: `UUID` of the CapSense characteristic of the CapLED service
* `CAPLED_CAP_NOTIFICATION `: `UUID` of the CapSense description to enable/disable notifications


### CapLEDActivity

Create the class `CapLEDActivity` and import the following code:

```
public class CapLEDActivity extends extends FragmentActivity implements ActionBar.TabListener{    

  @Override
	public void onCreate(Bundle savedInstanceState) {
		super.onCreate(savedInstanceState);
		setContentView(R.layout.capled_activity);

		final ActionBar actionBar = getActionBar();
		actionBar.setNavigationMode(ActionBar.NAVIGATION_MODE_TABS);
	}

	@Override
	protected void onResume()
	{
 		super.onResume();
	}

	@Override
	protected void onPause() {
		super.onPause();
	}

	@Override
	protected void onDestroy()
	{
    		super.onDestroy();
	}

	@Override
	public void onTabSelected(ActionBar.Tab tab, FragmentTransaction fragmentTransaction) {
   		 mViewPager.setCurrentItem(tab.getPosition());
	}

	@Override
	public void onTabUnselected(ActionBar.Tab tab, FragmentTransaction fragmentTransaction) {
	}

	@Override
	public void onTabReselected(ActionBar.Tab tab, FragmentTransaction fragmentTransaction) {
	}

	public class SectionsPagerAdapter extends FragmentPagerAdapter {
    		public SectionsPagerAdapter(FragmentManager fm) {
       		super(fm);
   	}

	@Override
	public Fragment getItem(int position) {
      		switch(position) {
            		case 0: return CapLEDViewTab.newInstance(mDeviceName, mDeviceAddress);
            		case 1: return CapLEDSettingsTab.newInstance(mDeviceName, mDeviceAddress);
        		}
        		return null;
    	}

	@Override
	public int getCount() {
		return 2;
    	}

	@Override
	public CharSequence getPageTitle(int position) {
		switch (position) {
			case 0:
				return "View";
			case 1:
				return "Settings";
		}
        		return null;
	}
}
```

`setContentView(R.layout.capled_activity);` connects the UI of `CapLedActivity` with the created class and `actionBar.setNavigationMode(ActionBar.NAVIGATION_MODE_TABS);` activates the action bar of the tab menu on top of the activity.
All methods below `onTabSelected()` belong to the tab view of the `CapLedActivity`. In `getItem(...)` you register inside the switch case your tabs. If you want to add more tabs you have to add more cases to the switch case. `getCount` returns the amount of tabs that are used in this activity. `getPageTitle(...)` sets the UI name of the tab, which is presented later when you run the app.

Create the following global variables in `CapLedActivity`.

```
private SectionsPagerAdapter mSectionsPagerAdapter;
private ViewPager mViewPager;

public static String mDeviceName;
public static String mDeviceAddress;
public static final String EXTRAS_DEVICE_NAME = "DEVICE_NAME";
public static final String EXTRAS_DEVICE_ADDRESS = "DEVICE_ADDRESS";
```

`SectionsPagerAdapter` and `ViewPager` are needed for the Tab menu of the UI, so that you can later change between the `VIEW` and `SETTINGS` tab. `mDeviceName` and `mDeviceAddress` will save the BLE informations of your device and will be handled to the `VIEW` and `SETTINGS` tab.

Furthermore extend `onCreate()` with the following code:

```
mSectionsPagerAdapter = new SectionsPagerAdapter(getFragmentManager());
mViewPager = (ViewPager) findViewById(R.id.CapLEDTab);
mViewPager.setAdapter(mSectionsPagerAdapter);

mViewPager.setOnPageChangeListener(new ViewPager.SimpleOnPageChangeListener() {
    @Override
    public void onPageSelected(int position) {
        actionBar.setSelectedNavigationItem(position);
    }
});
for (int i = 0; i < mSectionsPagerAdapter.getCount(); i++) {
    actionBar.addTab(
            actionBar.newTab()
                    .setText(mSectionsPagerAdapter.getPageTitle(i))
                    .setTabListener(this));
}

final Intent intent = getIntent();
mDeviceName = intent.getStringExtra(EXTRAS_DEVICE_NAME);
mDeviceAddress = intent.getStringExtra(EXTRAS_DEVICE_ADDRESS);
```

In this part you configure the `ViewPager` and add the tabs to the `SectionsPagerAdapter`. Further informations about tabs in Android Java you can find [here](https://developer.android.com/training/implementing-navigation/lateral).

Your final `CapLedActivity` should look like [this](https://github.com/Echtzeitsysteme/able/blob/master/android/Application/src/main/java/de/tudarmstadt/es/capled/CapLEDActivity.java).

### Manifest
Every new Activity should be registered in the `AndroidManifest.xml` of the ABLE app. Therefor add your ActivityClass to the `<application> ... </applciation>` part of the `AndroidManifest.xml`. For the CapLED example we add:

`<activity android:name="de.tudarmstadt.es.capled.CapLEDActivity" />`

### CapLEDViewTab

Create the class `CapLEDViewTab` and import the following code.

```
public class CapLEDViewTab extends Fragment {
	private final static String TAG = CapLEDViewTab.class.getSimpleName();
	private String mDeviceAddress;
	private static Switch led_switch;
	private static boolean mLedSwitchState = false;
	private static String mCapSenseValue = "-1"; // This is the No Touch value (0xFFFF)
	private static ProgressBar capSenseProgressBar;
	private static TextView capSenseDataView;


	public static CapLEDViewTab newInstance(String mDeviceName, String mDeviceAddress) {
   		Bundle args = new Bundle();
   		args.putString("mDeviceName", mDeviceName);
   		args.putString("mDeviceAddress", mDeviceAddress);
   		CapLEDViewTab fragment = new CapLEDViewTab();
   		fragment.setArguments(args);
    		return fragment;
	}

	@Override
	public View onCreateView(LayoutInflater inflater, ViewGroup container, Bundle savedInstanceState) {

		View rootView = inflater.inflate(R.layout.capled_tab_view, container, false);
		Activity act = getActivity();
		mDeviceAddress = getArguments().getString("mDeviceAddress");

		led_switch = rootView.findViewById(R.id.led_switch);
		capSenseProgressBar = rootView.findViewById(R.id.capledProgressBar);
		capSenseDataView = rootView.findViewById(R.id.capSenseValue);
		capSenseProgressBar.setProgressTintList(ColorStateList.valueOf(Color.rgb(0, 159, 227)));
		capSenseProgressBar.setProgressBackgroundTintList(ColorStateList.valueOf(Color.rgb(19, 77, 101)));
		capSenseProgressBar.setProgress(0);

		led_switch.setOnCheckedChangeListener(new CompoundButton.OnCheckedChangeListener() {
			public void onCheckedChanged(CompoundButton buttonView, boolean isChecked) {
				writeLedCharacteristic(isChecked);
			}
		});
		return rootView;
	}

	@Override
	public void onPause() {
		super.onPause();
	}

	@Override
	public void onDestroy() {
		super.onDestroy();
	}

	public void setCapSenseView(int capSensePosition) {
    		if (mCapSenseValue.equals("-1")) {
			capSenseProgressBar.setProgress(0);
			capSenseDataView.setText(R.string.no_data);
		} else {
			capSenseProgressBar.setProgress(capSensePosition);
			capSenseDataView.setText(mCapSenseValue);
		}
	}
}
```

Because of the concept which android uses for activities you can look [here](https://developer.android.com/guide/components/activities/activity-lifecycle.html) to see when and why methods like `onCreate(), onPause()...` get called. Taking the `CapLedActivity.class` as reference you can see that in the beginning most of the attributes consider visible elements like buttons, switches or labels. In the method `onCreate()` those visible elements are set or their initial attributes used for example initial values(name, adress) which got passed during the activity call.

The method `onResume()` is important as it registers a [intent filter](https://developer.android.com/reference/android/content/IntentFilter.html) which was mentioned before. Without (un-)registration the class will not receive any kind of information from the events and their calls.
For your first activity you can copy paste this method as it is to every new activity without modification.
This is also for the following methods valid `onPause()` and `onDestroy()`.

### CapLEDSettingsTab

Further details about the `AndroidManifest.xml` you can find [here](https://developer.android.com/guide/topics/manifest/manifest-intro).


Now you're going to connect the UI elements to the activity. Create the following global variables for the UI elements.

```
private static Switch led_switch;
private static boolean mLedSwitchState = false;
private static String mCapSenseValue = "-1"; // This is the No Touch value (0xFFFF)
private static ProgressBar capSenseProgressBar;
private static TextView capSenseDataView;
```

In the method `onCreateView()` you're going to initializes these variables. First connect the layout file `capled_tab_view.xml` to the `CapLEDViewTab` activity. Copy this code to the beginning of `onCreateView()`.

```
View rootView = inflater.inflate(R.layout.capled_tab_view, container, false);
```

# Register at Service Registry
The service registry is the class that holds UUIDs and Class<?> pairs in a HashMap. To register your device in the ABLE framework you have to add your UUID and Class<?> pair to the registry. In our example we have the UUID `00000000-0000-1000-8000-00805f9b34f0` and the Class `CapLEDActivity `. So create a class `CapLEDServiceRegistryUpdatingBroadcastReceiver` that extends `ServiceRegistryUpdatingBroadcastReceiver` and implements the two methods shown below.

```
public class CapledServiceRegistryUpdater extends ServiceRegistryUpdatingBroadcastReceiver {

    @Override
    protected Class<? extends Activity> getActivityClass() {
        return CapLEDActivity.class;
    }

    @Override
    protected UUID getUuid() {
        return CapLEDConstants.CAPLED_SERVICE_UUID;
    }
}
```

If you have problems with creating your own Activity you can also use the `DeviceControlActivity.class`. This Activity connects to your BLE Server and shows you a list off all your characteristics.


# Connect to BLE

Now that we can access the given `UUIDs` through the interface we created, we can create an activity class.

**Important:** The newly created activity class has to implement the `BLEServiceListener` interface, this ensures that every case, which considers bluetooth connection, is handled by this activity.  

By looking at the `BLEServiceListener` interface one can see that it contains four method stubs.  
* `gattConnected()`: Set connection variable to true and update UI items.
* `gattDisconnected()`: Set connection variable to false and update UI items.
* `gattServiceDiscovered()`: This method is very important as it assign the attributes from the class to the correct corresponding attributes from the device.
* `dataAvailable(Intent intent)`: As soon as data is available from the BLE Server this method gets called.


To understand what they are for and when they got called you should take a look at the `BLEBroadcastReceiver.class`. This class is responsible to listen and call if any kind of event happened. At the bottom of the class you can find the current state, it listens for the following events:  

* `ACTION_GATT_CONNECTED`
* `ACTION_GATT_DISCONNECTED`
* `ACTION_GATT_SERVICE_DISCOVERED`  
* `ACTION_DATA_AVAILABLE`

If you want to add further elements please see this [reference](https://developer.android.com/reference/android/content/IntentFilter.html).    
Basically you need to look up which event triggers which keyword and add those to the existing list. Additionally one needs to edit the `onReceive(Context context, Intent intent)` method gets called if one of those event happen.

But for the beginning you can use these simple implementations of the most important methods.

```
private boolean mConnected = false;

public static BluetoothGattCharacteristic mLedCharacteristic;
private static BluetoothGattCharacteristic mCapsenseCharacteristic;
private static BluetoothGattDescriptor mCapSenseCccd;

private static String mCapSenseValue = "-1"; // a string to save the CapSense value
```

```
@Override
public void gattConnected() {
    mConnected = true;
}

@Override
public void gattDisconnected() {
    mConnected = false;
}

@Override
public void gattServicesDiscovered() {
    BluetoothGattService mService = BluetoothLeService.mBluetoothGatt.getService(CapLEDConstants.CAPLED_SERVICE_UUID);

    mLedCharacteristic = mService.getCharacteristic(CapLEDConstants.CAPLED_LED_CHARACTERISTIC_UUID);
    mCapsenseCharacteristic = mService.getCharacteristic(CapLEDConstants.CAPLED_CAP_CHARACTERISTIC_UUID);
    mCapSenseCccd = mCapsenseCharacteristic.getDescriptor(CapLEDConstants.CccdUUID);

    // You can read here informations, we use for example readLedCharacteristic() to check if the LED is on or off
    readLedCharacteristic();
}

@Override
public void dataAvailable(Intent intent) {
    String uuid = BluetoothLeService.getmCharacteristicToPass().getUuid().toString();
    if(uuid.equals(CapLEDConstants.CAPLED_CAP_CHARACTERISTIC_UUID.toString()))
    {
        mCapSenseValue = BluetoothLeService.getmCharacteristicToPass().getIntValue(BluetoothGattCharacteristic.FORMAT_SINT16,0).toString();
    }
}
```

A simple read command can look like this:

```
public void readLedCharacteristic() {
    if (BluetoothLeService.existBluetoothAdapter() == false || BluetoothLeService.existBluetoothGatt() == false) {
        Log.w(TAG, "BluetoothAdapter not initialized");
        return;
    }
    BluetoothLeService.genericReadCharacteristic(mLedCharacteristic);
}
```

If we want for example to write a value of a characteristic to turn on a LED we can call this functions:

```
mLedCharacteristic.setValue(byteVal);
BluetoothLeService.genericWriteCharacteristic(mLedCharacteristic);
```

Similar to that descriptions of a characteristic can be changed:

```
mCapSenseCccd.setValue(byteVal);
BluetoothLeService.mBluetoothGatt.writeDescriptor(mCapSenseCccd);
```

More details about Bluetooth® GATT layer you can find [here](http://dev.ti.com/tirex/content/simplelink_cc2640r2_sdk_1_35_00_33/docs/ble5stack/ble_user_guide/html/ble-stack/gatt.html).

# CY8CKIT-042-BLE-A

If you have the [CY8CKIT-042-BLE-A](http://www.cypress.com/documentation/development-kitsboards/cy8ckit-042-ble-bluetooth-low-energy-42-compliant-pioneer-kit) and want to test the CapLEDActivity control page, then you can continue with [this tutorial](https://github.com/Echtzeitsysteme/able/wiki/II.-Cypress®-CY8CKIT-042-BLE-A) to install [our PSoC code](https://github.com/Echtzeitsysteme/able/tree/master/capsenseled) on your kit.

1. [Creating UI elements](https://github.com/Echtzeitsysteme/able/wiki/I.-Tutorial#creating-ui-elements)
1. [CapLEDActivity](https://github.com/Echtzeitsysteme/able/wiki/I.-Tutorial#capledactivity)
1. [Manifest](https://github.com/Echtzeitsysteme/able/wiki/I.-Tutorial#manifest)
1. [CapLEDViewTab](https://github.com/Echtzeitsysteme/able/wiki/I.-Tutorial#capledviewtab)
1. [CapLEDSettingsTab](https://github.com/Echtzeitsysteme/able/wiki/I.-Tutorial#capledsettingstab)
1. [Register at Service Registry](https://github.com/Echtzeitsysteme/able/wiki/I.-Tutorial#register-at-service-registry)
1. [Connect to BLE](https://github.com/Echtzeitsysteme/able/wiki/I.-Tutorial#connect-to-ble)

#  Motivation
This step-by-step is for users that want to learn quickly the usage of the ABLE framework.
Therefore, an example with an IoT device is used to describe how to add your own device to the framework.
We will use a platform of the company Cypress® with a capacitive touch sensor and a RGB LED for this tutorial.

The ABLE app starts with a start screen, where you can scan BLE devices in your radius. You can connect to BLE devices and read their services and characteristics by default. For this view you need no additional coding.
If you want to build up your own custom control page, then you can register your service `UUID` in ABLE.
By clicking your own device, which you will have registered in ABLE, you will be redirected to your control page.
In this example you will develop a custom page, where you can toggle a RGB led and read sensor data from a capacitive sensor.

<table border="0">
<tr>
<td>
<img src="https://raw.githubusercontent.com/Echtzeitsysteme/able/master/android/screenshots/ABLE1.png" height ="500px" />
</td>
<td>
<img src="https://github.com/Echtzeitsysteme/able/blob/puria-dev/wiki/able_scan.png" height ="500px" />
</td>
</tr>
</table>

# Prerequisites
Before you start this tutorial make sure, that you have installed the following softwares.
* JDK 8: [Download](http://www.oracle.com/technetwork/java/javase/overview/index.html)
* Android Studio: [Download](https://developer.android.com/studio/#downloads) | [Installation tutorial](https://developer.android.com/studio/install)
  * Android SDK 26 & Android Build Tools v26
* ABLE framework: [Download](https://github.com/Echtzeitsysteme/able/archive/master.zip)

# Importing the framework
As a first step import the framework from the folder `able-master/android` inside the Able archive and start Android Studio. Select in Android Studio `Open an existing Android Studio project` you will be prompted to navigate to the project directory. Choose `able-master/android` if you downloaded the archive. Follow the instructions receiving from the IDE considering setup, the initialization might take time.

### Android Gradle Plugin Update Recommended
Android Studio will ask you to update Grade, but don't update your gradle plugin and choose `Don't remind me again for this project`.

<table border="0">
<tr align="center" style="height: 100px;">
<img src="https://github.com/Echtzeitsysteme/able/blob/puria-dev/wiki/DontRemindMe.png" height="200px"/>
</tr>
</table>

### Developer mode on smartphone
Activate the developer mode on your phone to install Able on your device.  [Here](https://developer.android.com/studio/debug/dev-options) is shown how you can activate the developer mode in Android.

### Installation on device
Connect your device to your computer and ensure that your android device is in developer mode. You can deploy that imported project to your device via `Run -> Debug Application` and choosing your device. On the home screen of the ABLE app activate location permissions and bluetooth. Then you can test the BLE scan and connect to a BLE device to read its services and characteristics. This concludes the initial setup for Android Studio.
Next step will introduce how you can build your own activity to observe and control your BLE hardware.

# Creating an Activity
### Why do I need an Activity?

<table border="0">
<tr>
<td>
<img src="https://github.com/Echtzeitsysteme/able/blob/puria-dev/wiki/big_picture.png" width ="100%" />
</td>
</tr>
</table>

After the scanning process in the ABLE app you can choose between the devices that are found. To have a specific control page for your device, you have to create your own activity.
### Package creation
Use the navigator on the left side of Android Studio and go to the folder `Application/Java/de.tu.darmstadt.es` and Right-click `new package` with actually a name of your choice. In this case we use `capled` for our example. In the package create the classes `CapLEDActivity`,`CapLEDViewTab`, `CapLEDSettingsTab`, `CapLEDServiceRegistryUpdater` and the interface `CapLEDConstants`.

<table border="0">
<tr align="center" style="height: 100px;">
<img src="https://github.com/Echtzeitsysteme/able/blob/puria-dev/wiki/new_package.png" height="200px"/>
</tr>
</table>

### Creating UI elements

To separate the frontend and backend you will use the concept of [fragments](https://developer.android.com/guide/components/fragments) in Android. In combination with [PageViewer](https://developer.android.com/training/animation/screen-slide) you will build a UI, that will have a `VIEW` section and a `SETTINGS` section.
In `VIEW` you will implement a toggle for the LED and a progress bar to display the status of the capacitive sensor.
In `SETTINGS` you will implement a toggle that will activate notifications for new capacitive sensor values and button to disconnect the connection.


The result should look like this:
<table>
<tr>
<td>
<img src="https://github.com/Echtzeitsysteme/able/blob/puria-dev/wiki/capled_view.png" height="500px" />
</td>
<td>
<img src="https://github.com/Echtzeitsysteme/able/blob/puria-dev/wiki/capled_settings.png" height="500px" />
</td>
<tr/>
</table>

Next you are going to create 3 XML files for the CapLED UI. In `Android Studio` go to `File > New > XML > Layout XML File`.
Create the following files: `capled_activity.xml`, `capled_tab_settings.xml` and `capled_tab_view.xml`.
Open `capled_activity.xml` and insert the following code inside `capled_activity.xml`.

```
<?xml version="1.0" encoding="utf-8"?>
<android.support.v4.view.ViewPager xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:tools="http://schemas.android.com/tools"
    android:id="@+id/CapLEDTab"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    tools:context="de.tudarmstadt.es.capled.CapLEDActivity" />
```

This is a basic android definition of a ViewPage element, which you will need to create applications with tabs.
Now you are going to define the elements of the `VIEW` tab and the `SETTINGS` tab.
Android layouts are described as XML files and build up from basic elements. For the CapLED example the following layout elements will be interesting for you:
* `TextView` is used to print `String` objects on the UI.
* `ImageView` is used to include images to the UI.
* `LinearLayout` is used to group UI elements horizontally or vertically.
* `Switch` is a switch button which you can toggle to set a boolean.
* `Button` is a clickable button, whose behaviour you can program.
* `ProgressBar` is a UI elements, which you can use to display the capacitive sensor touch position.

XML is a hierarchical language, you can define children elements by adding children elements inside the borders of a element. The beginning of a XML element is defined by `<elementName>` and the end by `</elementName>`. Open `capled_tab_view.xml` and rebuild the following simplified structure:
```
<LinearLayout> <!-- group element for all vertical elements  -->
    <ImageView> <!-- CapLED welcome image -->
    </ImageView>
    <TextView> <!-- CapLED welcome text -->
    </TextView>
    <Switch> <!-- Red LED switch -->
    </Switch>
    <TextView>
    </TextVie>
</LinearLayout>
```
Use the GUI tools of Android Studio and create the UI of the view tab. In the following picture the important tools of Android Studio are marked in green and orange. The palette (green) offers you the UI elements, which you insert into the component tree (orange).

<table>
<tr>
<td>
<img src="https://github.com/Echtzeitsysteme/able/blob/puria-dev/wiki/tab_view.png" width="100%" />
</td>
<tr/>
</table>

You can define text attributes of UI elements by `android:text="Your Text here"`. For a better structure you should use the predefined `strings.xml` in `Application/res/values` and define a constant for your string.
In this XML-file a string can be defined for example by this code:

```
<string name="disconnected">Disconnected</string>
```

Your final `capled_tab_view.xml` should look like this:

```
<LinearLayout xmlns:android="http://schemas.android.com/apk/res/android"
xmlns:app="http://schemas.android.com/apk/res-auto"
android:layout_width="match_parent"
android:layout_height="wrap_content"
android:fontFamily="sans-serif-condensed"
android:orientation="vertical"
android:switchTextAppearance="@style/TextAppearance.AppCompat.Light.SearchResult.Subtitle"
android:scrollbars="vertical">
    <ImageView
        android:layout_width="fill_parent"
        android:layout_height="70dp"
        android:layout_marginBottom="0dp"
        android:layout_marginLeft="50dp"
        android:layout_marginRight="50dp"
        android:layout_marginTop="30dp"
        android:src="@drawable/capled" />

    <TextView
        android:id="@+id/textView2"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:layout_marginTop="15dp"
        android:layout_marginBottom="15dp"
        android:fontFamily="sans-serif-condensed"
        android:paddingLeft="15dp"
        android:paddingRight="15dp"
        android:paddingTop="15dp"
        android:text="@string/capledWelcome"
        android:textSize="18sp" />

    <Switch
        android:id="@+id/led_switch"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:layout_marginBottom="15dp"
        android:layout_marginLeft="15dp"
        android:layout_marginRight="15dp"
        android:layout_marginTop="15dp"
        android:fontFamily="sans-serif-condensed"
        android:switchTextAppearance="@style/TextAppearance.AppCompat.Light.SearchResult.Subtitle"
        android:text="@string/RedLED"
        android:textOff="OFF"
        android:textOn="ON"
        android:textSize="20sp"
        android:textStyle="bold" />

    <TextView
        android:id="@+id/capsense_status"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:layout_marginTop="15dp"
        android:fontFamily="sans-serif-condensed"
        android:paddingLeft="15dp"
        android:paddingRight="15dp"
        android:layout_marginBottom="10dp"
        android:paddingTop="0dp"
        android:text="@string/capSenseHeader"
        android:textColor="#000"
        android:textSize="20sp"
        android:textStyle="bold" />

    <ProgressBar
        android:id="@+id/capledProgressBar"
        style="@android:style/Widget.ProgressBar.Horizontal"
        android:layout_width="match_parent"
        android:layout_height="46dp"
        android:layout_marginLeft="15dp"
        android:layout_marginRight="15dp"
        android:max="100" />

    <LinearLayout
        android:layout_width="match_parent"
        android:layout_height="match_parent"
        android:layout_marginLeft="15dp"
        android:layout_marginRight="15dp"
        android:layout_marginTop="15dp"
        android:orientation="horizontal">

        <TextView
            android:layout_width="wrap_content"
            android:layout_height="wrap_content"
            android:text="@string/capSenseValue"
            android:textSize="18sp" />

        <TextView
            android:id="@+id/capSenseValue"
            android:layout_width="match_parent"
            android:layout_height="wrap_content"
            android:layout_marginBottom="20dp"
            android:layout_marginLeft="10dp"
            android:text="@string/no_data"
            android:textAlignment="textEnd"
            android:textSize="18sp" />
    </LinearLayout>

</LinearLayout>
```
Open `capled_tab_settings.xml` and create a component tree like on the next image.
<table>
<tr>
<td>
<img src="https://github.com/Echtzeitsysteme/able/blob/puria-dev/wiki/tab_settings.png" width="100%" />
</td>
<tr/>
</table>

Your final `capled_tab_settings.xml` should look like this:
```
<LinearLayout xmlns:android="http://schemas.android.com/apk/res/android"
xmlns:app="http://schemas.android.com/apk/res-auto"
android:layout_width="match_parent"
android:layout_height="wrap_content"
android:fontFamily="sans-serif-condensed"
android:orientation="vertical"
android:switchTextAppearance="@style/TextAppearance.AppCompat.Light.SearchResult.Subtitle"
android:scrollbars="vertical">

<TextView
    android:id="@+id/textView2"
    android:layout_width="match_parent"
    android:layout_height="wrap_content"
    android:layout_marginTop="15dp"
    android:layout_marginBottom="15dp"
    android:fontFamily="sans-serif-condensed"
    android:paddingLeft="15dp"
    android:paddingRight="15dp"
    android:paddingTop="15dp"
    android:text="@string/capledWelcomeSettings"
    android:textSize="18sp" />


<LinearLayout
    android:layout_width="match_parent"
    android:layout_height="wrap_content"
    android:orientation="horizontal"
    android:layout_marginTop="5dp"
    android:layout_marginLeft="15dp"
    android:layout_marginRight="15dp">

    <TextView
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:fontFamily="sans-serif-condensed"
        android:switchTextAppearance="@style/TextAppearance.AppCompat.Light.SearchResult.Subtitle"
        android:text="@string/label_device_address"
        android:textSize="18sp" />

    <TextView
        android:id="@+id/device_address"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:fontFamily="sans-serif-condensed"
        android:switchTextAppearance="@style/TextAppearance.AppCompat.Light.SearchResult.Subtitle"
        android:textSize="18sp"
        android:layout_marginLeft="10dp"/>
</LinearLayout>

<LinearLayout
    android:layout_width="match_parent"
    android:layout_height="wrap_content"
    android:orientation="horizontal"
    android:layout_marginLeft="15dp"
    android:layout_marginRight="15dp">

    <TextView
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:fontFamily="sans-serif-condensed"
        android:switchTextAppearance="@style/TextAppearance.AppCompat.Light.SearchResult.Subtitle"
        android:text="@string/label_state"
        android:textSize="18sp" />


    <TextView
        android:id="@+id/connection_state"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:text="@string/disconnected"
        android:textAlignment="textEnd"
        android:textSize="18sp"
        android:layout_marginLeft="10dp"/>
</LinearLayout>

<LinearLayout
    android:layout_width="match_parent"
    android:layout_height="wrap_content"
    android:orientation="horizontal"
    android:layout_marginLeft="15dp"
    android:layout_marginRight="15dp">

    <TextView
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:text="@string/label_data"
        android:textSize="18sp" />

    <TextView
        android:id="@+id/data_value"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:text="@string/no_data"
        android:textAlignment="textEnd"
        android:textSize="18sp"
        android:layout_marginLeft="10dp"
        android:layout_marginBottom="20dp"/>
</LinearLayout>

    <Switch
    android:id="@+id/capsense_switch"
    android:layout_width="match_parent"
    android:layout_height="wrap_content"
    android:layout_marginBottom="15dp"
    android:layout_marginLeft="15dp"
    android:layout_marginRight="15dp"
    android:layout_marginTop="15dp"
    android:fontFamily="sans-serif-condensed"
    android:switchTextAppearance="@style/TextAppearance.AppCompat.Light.SearchResult.Subtitle"
    android:text="@string/Notify"
    android:textSize="20sp"
    android:textStyle="bold"
    android:textOff="OFF"
    android:textOn="ON"/>

    <Button
        android:id="@+id/capledConnect"
        style="@android:style/Widget.Holo.Button"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:layout_marginBottom="15dp"
        android:layout_marginLeft="15dp"
        android:layout_marginRight="15dp"
        android:layout_marginTop="30dp"
        android:fontFamily="sans-serif-condensed"
        android:text="@string/menu_connect"
        android:textStyle="bold" />
</LinearLayout>
```

### CapLedConstants
In `CapLEDConstants` we save the `UUIDs` of our BLE connection as variables.

```
    UUID CAPLED_SERVICE_UUID = UUID.fromString("00000000-0000-1000-8000-00805f9b34f0");
    UUID CAPLED_LED_CHARACTERISTIC_UUID = UUID.fromString("00000000-0000-1000-8000-00805f9b34f1");
    UUID CAPLED_CAP_CHARACTERISTIC_UUID = UUID.fromString("00000000-0000-1000-8000-00805f9b34f2");
    UUID CAPLED_CAP_NOTIFICATION = UUID.fromString("00002902-0000-1000-8000-00805f9b34fb");
```
* `CAPLED_SERVICE_UUID`: We need a unique `UUID` which helps us to separate our CapLED service from other service found in the BLE scan of ABLE. Furthermore you add this `UUID` later in this tutorial to the `ServiceRegistry`.
* `CAPLED_LED_CHARACTERISTIC_UUID`: `UUID` of the LED characteristic of the CapLED service
* `CAPLED_CAP_CHARACTERISTIC_UUID`: `UUID` of the CapSense characteristic of the CapLED service
* `CAPLED_CAP_NOTIFICATION `: `UUID` of the CapSense description to enable/disable notifications


### CapLEDActivity

Create the class `CapLEDActivity` and import the following code:

```
public class CapLEDActivity extends extends FragmentActivity implements ActionBar.TabListener{    

  @Override
	public void onCreate(Bundle savedInstanceState) {
		super.onCreate(savedInstanceState);
		setContentView(R.layout.capled_activity);

		final ActionBar actionBar = getActionBar();
		actionBar.setNavigationMode(ActionBar.NAVIGATION_MODE_TABS);
	}

	@Override
	protected void onResume()
	{
 		super.onResume();
	}

	@Override
	protected void onPause() {
		super.onPause();
	}

	@Override
	protected void onDestroy()
	{
    		super.onDestroy();
	}

	@Override
	public void onTabSelected(ActionBar.Tab tab, FragmentTransaction fragmentTransaction) {
   		 mViewPager.setCurrentItem(tab.getPosition());
	}

	@Override
	public void onTabUnselected(ActionBar.Tab tab, FragmentTransaction fragmentTransaction) {
	}

	@Override
	public void onTabReselected(ActionBar.Tab tab, FragmentTransaction fragmentTransaction) {
	}

	public class SectionsPagerAdapter extends FragmentPagerAdapter {
    		public SectionsPagerAdapter(FragmentManager fm) {
       		super(fm);
   	}

	@Override
	public Fragment getItem(int position) {
      		switch(position) {
            		case 0: return CapLEDViewTab.newInstance(mDeviceName, mDeviceAddress);
            		case 1: return CapLEDSettingsTab.newInstance(mDeviceName, mDeviceAddress);
        		}
        		return null;
    	}

	@Override
	public int getCount() {
		return 2;
    	}

	@Override
	public CharSequence getPageTitle(int position) {
		switch (position) {
			case 0:
				return "View";
			case 1:
				return "Settings";
		}
        		return null;
	}
}
```

`setContentView(R.layout.capled_activity);` connects the UI of `CapLedActivity` with the created class and `actionBar.setNavigationMode(ActionBar.NAVIGATION_MODE_TABS);` activates the action bar of the tab menu on top of the activity.
All methods below `onTabSelected()` belong to the tab view of the `CapLedActivity`. In `getItem(...)` you register inside the switch case your tabs. If you want to add more tabs you have to add more cases to the switch case. `getCount` returns the amount of tabs that are used in this activity. `getPageTitle(...)` sets the UI name of the tab, which is presented later when you run the app.

Create the following global variables in `CapLedActivity`.

```
private SectionsPagerAdapter mSectionsPagerAdapter;
private ViewPager mViewPager;

public static String mDeviceName;
public static String mDeviceAddress;
public static final String EXTRAS_DEVICE_NAME = "DEVICE_NAME";
public static final String EXTRAS_DEVICE_ADDRESS = "DEVICE_ADDRESS";
```

`SectionsPagerAdapter` and `ViewPager` are needed for the Tab menu of the UI, so that you can later change between the `VIEW` and `SETTINGS` tab. `mDeviceName` and `mDeviceAddress` will save the BLE informations of your device and will be handled to the `VIEW` and `SETTINGS` tab.

Furthermore extend `onCreate()` with the following code:

```
mSectionsPagerAdapter = new SectionsPagerAdapter(getFragmentManager());
mViewPager = (ViewPager) findViewById(R.id.CapLEDTab);
mViewPager.setAdapter(mSectionsPagerAdapter);

mViewPager.setOnPageChangeListener(new ViewPager.SimpleOnPageChangeListener() {
    @Override
    public void onPageSelected(int position) {
        actionBar.setSelectedNavigationItem(position);
    }
});
for (int i = 0; i < mSectionsPagerAdapter.getCount(); i++) {
    actionBar.addTab(
            actionBar.newTab()
                    .setText(mSectionsPagerAdapter.getPageTitle(i))
                    .setTabListener(this));
}

final Intent intent = getIntent();
mDeviceName = intent.getStringExtra(EXTRAS_DEVICE_NAME);
mDeviceAddress = intent.getStringExtra(EXTRAS_DEVICE_ADDRESS);
```

In this part you configure the `ViewPager` and add the tabs to the `SectionsPagerAdapter`. Further informations about tabs in Android Java you can find [here](https://developer.android.com/training/implementing-navigation/lateral).

Your final `CapLedActivity` should look like [this](https://github.com/Echtzeitsysteme/able/blob/master/android/Application/src/main/java/de/tudarmstadt/es/capled/CapLEDActivity.java).

### Manifest
Every new Activity should be registered in the `AndroidManifest.xml` of the ABLE app. Therefor add your ActivityClass to the `<application> ... </applciation>` part of the `AndroidManifest.xml`. For the CapLED example we add:

`<activity android:name="de.tudarmstadt.es.capled.CapLEDActivity" />`

### CapLEDViewTab

Because of the concept which android uses for activities you can look [here](https://developer.android.com/guide/components/activities/activity-lifecycle.html) to see when and why methods like `onCreate(), onPause()...` get called. Taking the `CapLedActivity.class` as reference you can see that in the beginning most of the attributes consider visible elements like buttons, switches or labels. In the method `onCreate()` those visible elements are set or their initial attributes used for example initial values(name, adress) which got passed during the activity call.

The method `onResume()` is important as it registers a [intent filter](https://developer.android.com/reference/android/content/IntentFilter.html) which was mentioned before. Without (un-)registration the class will not receive any kind of information from the events and their calls.
For your first activity you can copy paste this method as it is to every new activity without modification.
This is also for the following methods valid `onPause()` and `onDestroy()`.

### CapLEDSettingsTab

Further details about the `AndroidManifest.xml` you can find [here](https://developer.android.com/guide/topics/manifest/manifest-intro).


Now you're going to connect the UI elements to the activity. Create the following global variables for the UI elements.

```
private static Switch led_switch;
private static boolean mLedSwitchState = false;
private static String mCapSenseValue = "-1"; // This is the No Touch value (0xFFFF)
private static ProgressBar capSenseProgressBar;
private static TextView capSenseDataView;
```

In the method `onCreateView()` you're going to initializes these variables. First connect the layout file `capled_tab_view.xml` to the `CapLEDViewTab` activity. Copy this code to the beginning of `onCreateView()`.

```
View rootView = inflater.inflate(R.layout.capled_tab_view, container, false);
```

# Register at Service Registry
The service registry is the class that holds UUIDs and Class<?> pairs in a HashMap. To register your device in the ABLE framework you have to add your UUID and Class<?> pair to the registry. In our example we have the UUID `00000000-0000-1000-8000-00805f9b34f0` and the Class `CapLEDActivity `. So create a class `CapLEDServiceRegistryUpdatingBroadcastReceiver` that extends `ServiceRegistryUpdatingBroadcastReceiver` and implements the two methods shown below.

```
public class CapledServiceRegistryUpdater extends ServiceRegistryUpdatingBroadcastReceiver {

    @Override
    protected Class<? extends Activity> getActivityClass() {
        return CapLEDActivity.class;
    }

    @Override
    protected UUID getUuid() {
        return CapLEDConstants.CAPLED_SERVICE_UUID;
    }
}
```

If you have problems with creating your own Activity you can also use the `DeviceControlActivity.class`. This Activity connects to your BLE Server and shows you a list off all your characteristics.


# Connect to BLE

Now that we can access the given `UUIDs` through the interface we created, we can create an activity class.

**Important:** The newly created activity class has to implement the `BLEServiceListener` interface, this ensures that every case, which considers bluetooth connection, is handled by this activity.  

By looking at the `BLEServiceListener` interface one can see that it contains four method stubs.  
* `gattConnected()`: Set connection variable to true and update UI items.
* `gattDisconnected()`: Set connection variable to false and update UI items.
* `gattServiceDiscovered()`: This method is very important as it assign the attributes from the class to the correct corresponding attributes from the device.
* `dataAvailable(Intent intent)`: As soon as data is available from the BLE Server this method gets called.


To understand what they are for and when they got called you should take a look at the `BLEBroadcastReceiver.class`. This class is responsible to listen and call if any kind of event happened. At the bottom of the class you can find the current state, it listens for the following events:  

* `ACTION_GATT_CONNECTED`
* `ACTION_GATT_DISCONNECTED`
* `ACTION_GATT_SERVICE_DISCOVERED`  
* `ACTION_DATA_AVAILABLE`

If you want to add further elements please see this [reference](https://developer.android.com/reference/android/content/IntentFilter.html).    
Basically you need to look up which event triggers which keyword and add those to the existing list. Additionally one needs to edit the `onReceive(Context context, Intent intent)` method gets called if one of those event happen.

But for the beginning you can use these simple implementations of the most important methods.

```
private boolean mConnected = false;

public static BluetoothGattCharacteristic mLedCharacteristic;
private static BluetoothGattCharacteristic mCapsenseCharacteristic;
private static BluetoothGattDescriptor mCapSenseCccd;

private static String mCapSenseValue = "-1"; // a string to save the CapSense value
```

```
@Override
public void gattConnected() {
    mConnected = true;
}

@Override
public void gattDisconnected() {
    mConnected = false;
}

@Override
public void gattServicesDiscovered() {
    BluetoothGattService mService = BluetoothLeService.mBluetoothGatt.getService(CapLEDConstants.CAPLED_SERVICE_UUID);

    mLedCharacteristic = mService.getCharacteristic(CapLEDConstants.CAPLED_LED_CHARACTERISTIC_UUID);
    mCapsenseCharacteristic = mService.getCharacteristic(CapLEDConstants.CAPLED_CAP_CHARACTERISTIC_UUID);
    mCapSenseCccd = mCapsenseCharacteristic.getDescriptor(CapLEDConstants.CccdUUID);

    // You can read here informations, we use for example readLedCharacteristic() to check if the LED is on or off
    readLedCharacteristic();
}

@Override
public void dataAvailable(Intent intent) {
    String uuid = BluetoothLeService.getmCharacteristicToPass().getUuid().toString();
    if(uuid.equals(CapLEDConstants.CAPLED_CAP_CHARACTERISTIC_UUID.toString()))
    {
        mCapSenseValue = BluetoothLeService.getmCharacteristicToPass().getIntValue(BluetoothGattCharacteristic.FORMAT_SINT16,0).toString();
    }
}
```

A simple read command can look like this:

```
public void readLedCharacteristic() {
    if (BluetoothLeService.existBluetoothAdapter() == false || BluetoothLeService.existBluetoothGatt() == false) {
        Log.w(TAG, "BluetoothAdapter not initialized");
        return;
    }
    BluetoothLeService.genericReadCharacteristic(mLedCharacteristic);
}
```

If we want for example to write a value of a characteristic to turn on a LED we can call this functions:

```
mLedCharacteristic.setValue(byteVal);
BluetoothLeService.genericWriteCharacteristic(mLedCharacteristic);
```

Similar to that descriptions of a characteristic can be changed:

```
mCapSenseCccd.setValue(byteVal);
BluetoothLeService.mBluetoothGatt.writeDescriptor(mCapSenseCccd);
```

More details about Bluetooth® GATT layer you can find [here](http://dev.ti.com/tirex/content/simplelink_cc2640r2_sdk_1_35_00_33/docs/ble5stack/ble_user_guide/html/ble-stack/gatt.html).

# CY8CKIT-042-BLE-A

If you have the [CY8CKIT-042-BLE-A](http://www.cypress.com/documentation/development-kitsboards/cy8ckit-042-ble-bluetooth-low-energy-42-compliant-pioneer-kit) and want to test the CapLEDActivity control page, then you can continue with [this tutorial](https://github.com/Echtzeitsysteme/able/wiki/II.-Cypress®-CY8CKIT-042-BLE-A) to install [our PSoC code](https://github.com/Echtzeitsysteme/able/tree/master/capsenseled) on your kit.
