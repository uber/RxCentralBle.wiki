![RxCentralBle Design](https://s3.amazonaws.com/uber-static/firefly/RxCentralBle.png "RxCentralBle Design")

There is a series of common procedures that any central device (i.e. mobile device) must perform to successfully connect to and communicate with a peripheral:

  - _Bluetooth State Detection_ - we must know the state of the Bluetooth Radio, and if the platform supports Bluetooth
  - _Scanning_ - the central must scan for peripherals to connect to
  - _Discovery_ - the central must handle discovery of eligible peripherals
  - _Connection Request_ - the central must request a connection to a discovered peripheral
  - _Connection Callbacks_ - the central must handle changes to connection state to the peripheral
  - _GATT Operations_ - the central must be able to issue GATT operations to the peripheral
  - _GATT Callbacks_ - the central must handle results of GATT operations and handle peripheral-initiated notifications 
    
### RxCentralBle boils this down to three logical objects:

  - **BluetoothDetector**
    - _Bluetooth State Detection_
  - **ConnectionManager**
    - _Scanning, Discovery, Connection Request, Connection Callbacks_
  - **GattManager**
    - _GATT Operations, GATT Callbacks_