## LongRunningBluetoothPeripheraliOSExample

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

To verify that the project is advertising correctly return to the OSX device, goto the Bluetooth Explorer application, select `Devices->Low Energy Devices` and press the `Start Scanning` button.  You should see this:

<img src="http://www.stonehill.edu/compsci/bdugan/LongRunningTaskBluetoothPeripheraliOSExample/ScreenshotIII.png" height=500/>

Select iOS device (in this example it is `Crealock`) and press the `Connect` button and you should see something like this:

<img src="http://www.stonehill.edu/compsci/bdugan/LongRunningTaskBluetoothPeripheraliOSExample/ScreenshotIV.png" height=500/>

The most important service listed is the one with the UUID `E20A39F4-73F5-4BC4-A12F-17D1AD07A961`, that is the bluetooth service that the iOS app is advertising.  If you click on this service in bluetooth explorer you will see the characteristic UUID `08590F7E-DB05-467E-8757-72F6FAEB13D4`.

If you do not see the service, then make sure that the iOS app is running.  If the iOS app is running, then stop the app and repeat the setup process described above.  Hopefully this will clear out the bluetooth caches on both devices.

### Discovering the iOS Device Bluetooth Low Energy UUID
Download and install the OSX app `LightBlue`, a low energy bluetooth explorer.  This explorer will allow you to discover the peripheral UUID assigned to the iOS device by the iOS <-> OSX interaction. We need to use an OSX app separate from bluetooth explorer because there isn't a mechanism to display the peripheral UUID in bluetooth explorer. NOTE: This UUID is not unique to the iOS device, nor is it unique to the interaction over the long term, so periodically you may need to rediscover the peripheral UUID.

Run `LightBlue`, click on the iOS device to connect, and press the button `View Log`.  You should see something that looks like this:

<img src="http://www.stonehill.edu/compsci/bdugan/LongRunningTaskBluetoothPeripheraliOSExample/ScreenshotV.png" height=500/>

Here the iOS device peripheral name is `Crealock`, but through the log file we see that the peripheral UUID is: `1DA9F086-BC69-4C3A-9384-A3EC78155506`.

### Running the OSX Application

If the service with the UUID  `E20A39F4-73F5-4BC4-A12F-17D1AD07A961` and the characteristic UUID `08590F7E-DB05-467E-8757-72F6FAEB13D4` is appearing in the Bluetooth Explorer Low Energy Devices tool, then run the OSX application `LongRunningBluetoothCentralOSXExample` located [here](https://github.com/drbobdugan/LongRunningBluetoothCentralOSXExample).

*NOTE*: Before running the application, edit the file `TransferService.h` replace the peripheral constant in this line:

    #define PERIPHERAL_UUID                 @"1DA9F086-BC69-4C3A-9384-A3EC78155506"

with the peripheral constant you discovered using `LightBlue`.

When you run the OSX application with the iOS application in the foreground you will see this output on the OSX side:

    2016-01-08 10:37:50.264 CocoaBluetoothExample[1242:58939] -[AppDelegate applicationWillFinishLaunching:]
    2016-01-08 10:37:50.825 CocoaBluetoothExample[1242:58939] -[AppDelegate applicationDidFinishLaunching:]:
    2016-01-08 10:37:50.830 CocoaBluetoothExample[1242:58939] $-[AppDelegate centralManagerDidUpdateState:]:
    2016-01-08 10:37:50.830 CocoaBluetoothExample[1242:58939] -[AppDelegate centralManagerDidUpdateState:]: peripheral: <CBPeripheral: 0x6180000a33c0 identifier = 1DA9F086-BC69-4C3A-9384-A3EC78155506, Name = "Crealock", state = disconnected>
    2016-01-08 10:37:51.080 CocoaBluetoothExample[1242:58939] -[AppDelegate applicationWillBecomeActive:]
    2016-01-08 10:37:51.080 CocoaBluetoothExample[1242:58939] -[AppDelegate applicationDidBecomeActive:]
    2016-01-08 10:37:51.081 CocoaBluetoothExample[1242:58939] -[AppDelegate centralManager:didConnectPeripheral:]: Peripheral Connected
    2016-01-08 10:37:51.218 CocoaBluetoothExample[1242:58939] -[AppDelegate peripheral:didDiscoverCharacteristicsForService:error:]: service: <CBService: 0x61800006cc40>, service.UUID: Unknown (<e20a39f4 73f54bc4 a12f17d1 ad07a961>) service.characterisicts: (
        "<CBCharacteristic: 0x6080000815e0>"
    )
    2016-01-08 10:37:51.267 CocoaBluetoothExample[1242:58939] -[AppDelegate peripheral:didUpdateNotificationStateForCharacteristic:error:]: 
    2016-01-08 10:37:51.268 CocoaBluetoothExample[1242:58939] -[AppDelegate peripheral:didUpdateNotificationStateForCharacteristic:error:]: Notification began on <CBCharacteristic: 0x6080000815e0>
    2016-01-08 10:37:51.268 CocoaBluetoothExample[1242:58939] -[AppDelegate peripheral:didUpdateValueForCharacteristic:error:]: 
    2016-01-08 10:37:51.268 CocoaBluetoothExample[1242:58939] Received: Hello from a bluetoo
    2016-01-08 10:37:51.280 CocoaBluetoothExample[1242:58939] -[AppDelegate peripheral:didUpdateValueForCharacteristic:error:]: 
    2016-01-08 10:37:51.280 CocoaBluetoothExample[1242:58939] Received: th peripheral.  Hope
    2016-01-08 10:37:51.280 CocoaBluetoothExample[1242:58939] -[AppDelegate peripheral:didUpdateValueForCharacteristic:error:]: 
    2016-01-08 10:37:51.280 CocoaBluetoothExample[1242:58939] Received:  you get this just f
    2016-01-08 10:37:51.281 CocoaBluetoothExample[1242:58939] -[AppDelegate peripheral:didUpdateValueForCharacteristic:error:]: 
    2016-01-08 10:37:51.281 CocoaBluetoothExample[1242:58939] Received: ine!
    2016-01-08 10:37:51.292 CocoaBluetoothExample[1242:58939] -[AppDelegate peripheral:didUpdateValueForCharacteristic:error:]: 
    2016-01-08 10:37:51.292 CocoaBluetoothExample[1242:58939] Received: EOM
    2016-01-08 10:37:51.293 CocoaBluetoothExample[1242:58939] -[AppDelegate centralManager:didDisconnectPeripheral:error:]: 
    2016-01-08 10:37:57.883 CocoaBluetoothExample[1242:58939] -[AppDelegate applicationWillResignActive:]
    2016-01-08 10:37:57.884 CocoaBluetoothExample[1242:58939] -[AppDelegate applicationDidResignActive:]

You will see this output from the iOS app:

    2016-01-08 10:12:12.008 BTLE Transfer[219:4082] -[AppDelegate application:didFinishLaunchingWithOptions:]: launchOptions:(null) FOREGROUND TASK
    2016-01-08 10:12:12.009 BTLE Transfer[219:4082] State: Inactive, BackgroundTimeRemaining: Infinite
    2016-01-08 10:12:12.021 BTLE Transfer[219:4082] -[AppDelegate applicationDidBecomeActive:]
    2016-01-08 10:12:13.201 BTLE Transfer[219:4082] -[AppDelegate peripheralManagerDidUpdateState:]: peripheralManager powered on.
    2016-01-08 10:12:13.202 BTLE Transfer[219:4082] State: Active, BackgroundTimeRemaining: Infinite
    2016-01-08 10:12:13.203 BTLE Transfer[219:4082] -[AppDelegate peripheralManager:didAddService:error:]: service:<CBMutableService: 0x13e606c30 Primary = YES, UUID = E20A39F4-73F5-4BC4-A12F-17D1AD07A961, Included Services = (null), Characteristics = (
        "<CBMutableCharacteristic: 0x13e63e530 UUID = 08590F7E-DB05-467E-8757-72F6FAEB13D4, Value = (null), Properties = 0x10, Permissions = 0x1, Descriptors = (null), SubscribedCentrals = (\n)>"
    )> error:(null) 
    2016-01-08 10:12:13.204 BTLE Transfer[219:4082] State: Active, BackgroundTimeRemaining: Infinite
    2016-01-08 10:12:18.688 BTLE Transfer[219:4082] __47-[AppDelegate peripheralManagerDidUpdateState:]_block_invoke: started advertising with ServiceUUID: E20A39F4-73F5-4BC4-A12F-17D1AD07A961 and CharacteristicUUID: 08590F7E-DB05-467E-8757-72F6FAEB13D4
    2016-01-08 10:12:18.689 BTLE Transfer[219:4082] -[AppDelegate peripheralManagerDidStartAdvertising:error:]: peripheral:<CBPeripheralManager: 0x13e616880> error:(null) 
    2016-01-08 10:12:18.690 BTLE Transfer[219:4082] State: Active, BackgroundTimeRemaining: Infinite
    2016-01-08 10:37:51.251 BTLE Transfer[219:4082] -[AppDelegate peripheralManager:central:didSubscribeToCharacteristic:]: central subscribed to characteristic: localkey: kCBAdvDataLocalName dataserviceUUIDs: kCBAdvDataServiceUUIDs datasolicitedserviceuuidskey: kCBAdvDataSolicitedServiceUUIDs
    2016-01-08 10:37:51.252 BTLE Transfer[219:4082] State: Active, BackgroundTimeRemaining: Infinite
    2016-01-08 10:37:51.253 BTLE Transfer[219:4082] -[AppDelegate sendData]:
    2016-01-08 10:37:51.255 BTLE Transfer[219:4082] State: Active, BackgroundTimeRemaining: Infinite
    2016-01-08 10:37:51.255 BTLE Transfer[219:4082] Sent: Hello from a bluetoo
    2016-01-08 10:37:51.257 BTLE Transfer[219:4082] -[AppDelegate peripheralManagerIsReadyToUpdateSubscribers:]:
    2016-01-08 10:37:51.258 BTLE Transfer[219:4082] State: Active, BackgroundTimeRemaining: Infinite
    2016-01-08 10:37:51.258 BTLE Transfer[219:4082] -[AppDelegate sendData]:
    2016-01-08 10:37:51.259 BTLE Transfer[219:4082] State: Active, BackgroundTimeRemaining: Infinite
    2016-01-08 10:37:51.259 BTLE Transfer[219:4082] Sent: th peripheral.  Hope
    2016-01-08 10:37:51.260 BTLE Transfer[219:4082] -[AppDelegate peripheralManagerIsReadyToUpdateSubscribers:]:
    2016-01-08 10:37:51.261 BTLE Transfer[219:4082] State: Active, BackgroundTimeRemaining: Infinite
    2016-01-08 10:37:51.261 BTLE Transfer[219:4082] -[AppDelegate sendData]:
    2016-01-08 10:37:51.262 BTLE Transfer[219:4082] State: Active, BackgroundTimeRemaining: Infinite
    2016-01-08 10:37:51.262 BTLE Transfer[219:4082] Sent:  you get this just f
    2016-01-08 10:37:51.263 BTLE Transfer[219:4082] -[AppDelegate peripheralManagerIsReadyToUpdateSubscribers:]:
    2016-01-08 10:37:51.264 BTLE Transfer[219:4082] State: Active, BackgroundTimeRemaining: Infinite
    2016-01-08 10:37:51.264 BTLE Transfer[219:4082] -[AppDelegate sendData]:
    2016-01-08 10:37:51.265 BTLE Transfer[219:4082] State: Active, BackgroundTimeRemaining: Infinite
    2016-01-08 10:37:51.265 BTLE Transfer[219:4082] Sent: ine!
    2016-01-08 10:37:51.266 BTLE Transfer[219:4082] -[AppDelegate peripheralManagerIsReadyToUpdateSubscribers:]:
    2016-01-08 10:37:51.267 BTLE Transfer[219:4082] State: Active, BackgroundTimeRemaining: Infinite
    2016-01-08 10:37:51.268 BTLE Transfer[219:4082] -[AppDelegate sendData]:
    2016-01-08 10:37:51.268 BTLE Transfer[219:4082] State: Active, BackgroundTimeRemaining: Infinite
    2016-01-08 10:37:51.269 BTLE Transfer[219:4082] -[AppDelegate sendData]: send EOM succeeded.
    2016-01-08 10:37:51.299 BTLE Transfer[219:4082] -[AppDelegate peripheralManager:central:didUnsubscribeFromCharacteristic:]: central unsubscribed from characteristic (s)
    2016-01-08 10:37:51.301 BTLE Transfer[219:4082] State: Active, BackgroundTimeRemaining: Infinite
    2016-01-08 10:46:09.318 BTLE Transfer[219:4082] -[AppDelegate applicationWillResignActive:]
