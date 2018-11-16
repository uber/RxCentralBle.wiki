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