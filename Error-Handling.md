RxCentralBle uses two primary exception types to throw errors on reactive commands.  `ConnectionError` is used for any potentially recoverable error related to a connection, include basic disconnections.  `GattError` is used for any errors produced by `BluetoothGatt` and `BluetoothGattCallback`, and related functions.

Behind the scenes, as imperative calls are made to the Android Bluetooth API, errors are thrown on subjects using `onError` as the Bluetooth API produces those errors.  The design of RxCentralBle strongly encourages the developer to utilize ReactiveX retry operators in response to these errors.

Also of note, errors can be nested via the usual `getCause` functionality on standard Java exceptions.  This is leveraged in particular on `GattError` to express complex error conditions.


