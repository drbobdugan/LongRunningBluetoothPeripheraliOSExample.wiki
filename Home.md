# LongRunningBluetoothPeripheraliOSExample

A minimized project that demonstrates how use Bluetooth LE bluetooth-peripheral to implement long running tasks. The project has two major pieces:

- `LongRunningBluetoothPeripheraliOSExample`: a Bluetooth LE `CBPeripheralManager` app on an iOS device (this project)
- `LongRunningBluetoothCentralOSXExample`: a Bluetooth LE `CBCentralManager` app on an OSX device (located [here](https://github.com/drbobdugan/LongRunningBluetoothCentralOSXExample))

the code was derived from an Apple example located [here](https://developer.apple.com/library/ios/samplecode/BTLE_Transfer/Introduction/Intro.html)

### Setup
**READ CAREFULLY**: The setup for this project is very important if you want the iOS app to advertise its Bluetooth Peripheral LE services and the OSX app to be able see this advertising:

For the iOS device:
- uninstall the `LongRunningBluetoothPeripheraliOSExample` app from the iOS device
- turn Bluetooth on the iOS device off
- turn the iOS device off

For the OSX device:
- install the Apple `Bluetooth Explorer` utility from the xcode Hardware I/O Tooklit.
- run the `Bluetooth Explorer` utility select `Tools -> Modify Software & Device Configuration`
- check the boxes shown in the screenshot below, then press `Perform Actions` and wait for your computer to restart
<img src="http://www.stonehill.edu/compsci/bdugan/LongRunningTaskBluetoothPeripheraliOSExample/ScreenshotII.png" height=500/>
- after restart run the `Bluetooth Explorer` utility and select `Devices -> Low Energy Devices`

For the iOS device again:
- turn the iOS device on
- turn Bluetooth on the iOS device on

## LongRunningBluetoothPeripheraliOSExample

The `LongRunningBluetoothPeripheraliOSExample` xcode project should be imported into xcode and can be run from xcode (lots of good debugging feedback). After downloading, building, deploying, and running the project you will see a simple UI:

<img src="http://www.stonehill.edu/compsci/bdugan/LongRunningTaskBluetoothPeripheraliOSExample/Screenshot.png" height=500/>

to verify that the project is advertising correctly return to the OSX device, goto the Bluetooth Explorer application, select `Devices->Low Energy Devices` and press the `Start Scanning` button.  You should see this:

<img src="http://www.stonehill.edu/compsci/bdugan/LongRunningTaskBluetoothPeripheraliOSExample/ScreenshotIII.png" height=500/>

select iOS device (in this example it is `Crealock`) and you should see something like this:


<img src="http://www.stonehill.edu/compsci/bdugan/LongRunningTaskBluetoothPeripheraliOSExample/ScreenshotIV.png" height=500/>

