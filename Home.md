# LongRunningBluetoothPeripheraliOSExample

A minimized project that demonstrates how use Bluetooth LE bluetooth-peripheral to implement long running tasks. The project has two major pieces:

- `LongRunningBluetoothPeripheraliOSExample`: a Bluetooth LE `CBPeripheralManager` app on an iOS device (this project)
- `LongRunningBluetoothCentralOSXExample`: a Bluetooth LE `CBCentralManager` app on an OSX device (located [here](https://github.com/drbobdugan/LongRunningBluetoothCentralOSXExample))

the code was derived from an Apple example located [here](https://developer.apple.com/library/ios/samplecode/BTLE_Transfer/Introduction/Intro.html)

### LongRunningBluetoothPeripheraliOSExample Setup
The `LongRunningBluetoothPeripheraliOSExample` xcode project should be imported into xcode and can be run from xcode (lots of good debugging feedback). After downloading, building, deploying, and running the project you will see a simple UI:

![screenshot](http://www.stonehill.edu/compsci/bdugan/LongRunningTaskBluetoothPeripheraliOSExample/Screenshot.png height=500)