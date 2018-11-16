Almost exclusively, every action in RxCentralBle is triggered when you Observe that action.  This is the core principal of RxCentralBle.  This allows you to construct complex Observable streams of actions

## Design

![RxCentralBle Design](https://s3.amazonaws.com/uber-static/firefly/RxCentralBle.png "RxCentralBle Design")

There is a series of common procedures that any central device (i.e. mobile device) must perform to successfully connect to and communicate with a peripheral:

  - Bluetooth State Detection - we must know the state of the Bluetooth Radio, and if the platform supports Bluetooth
  - Scanning - the central must scan for peripherals to connect to
  - Discovery - the central must handle discovery of eligible peripherals
  - Connection Request - the central must request a connection to a discovered peripheral
  - Connection Callbacks - the central must handle changes to connection state to the peripheral
  - GATT Operations - the central must be able to issue GATT operations to the peripheral
  - GATT Callbacks - the central must handle results of GATT operations and handle peripheral-initiated notifications 
    
RxCentralBle boils this down to three primary objects where functionality is logically grouped:

  - BluetoothDetector
    - Bluetooth State Detection
  - ConnectionManager
    - Scanning, Discovery, Connection Request, Connection Callbacks
  - GattManager
    - GATT Operations, GATT Callbacks

RxCentralBle is a fully reactive, interface-driven library that allows a reactive application to easily integrate with Bluetooth LE peripherals.

RxCentralBle provides a novel manager-based approach to peripheral connectivity, eliminating the need for an application to keep track of BluetoothDevice references across connections.  Simply retry your connection subscription on errors and your managers will automatically be reconnected to your peripheral.

RxCentralBle also provides built in operation queuing that enforces serial communication with Android's BluetoothGatt and respects MTU size.  RxCentralBle provides a core set of operations for consumers to extend and implement as needed.

Finally, since everything is defined by interface, consumers can extend core implementations or even design their own implementations, creating custom functionality baked directly into the library without having to crack open the source code.  

Rejoice!

## Motivation

Over the last five years, since Android 4.3 introduced Bluetooth LE compatibility, the low level Android APIs have slowly, painfully evolved.  Over those five years, any Android engineer that regularly works with Bluetooth LE periperhals has re-implemented the same code over and over again - dealing with the implicit serial nature of BluetoothGatt, implementing two Bluetooth LE scanners (one each for JellyBean and one for Lollipop), implementing retry logic to handle Android's dreaded GATT errors (133 ring a bell?), the list goes on.

Additionally, with the advent (or [one may argue](https://blog.cleancoder.com/uncle-bob/2015/08/06/LetTheMagicDie.html) re-introduction) of reactive programming, a whole host of new challenges arise to create a reactive bridge between Android's imperative Bluetooth APIs and a consumer app based on RxJava.

For those tired of writing eerily similar, yet subtly different code for every Bluetooth LE peripheral, RxCentralBle provides a standardized, simple paradigm for connecting to and communicating with peripherals from the central role in a completely reactive manner.

## Applicability

RxCentralBle optimizes for the following use cases:

  - Where the ability to connect to and communicate with a Bluetooth LE peripheral is needed
  - Where the peripheral is Bluetooth 4.0 LE compliant and acts per the specification
  - Where the peripheral does not require Bluetooth 4.0 specified authentication
  - Where the peripheral is not an ultra-low power device