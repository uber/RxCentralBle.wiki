RxCentralBle provides a `CoreBluetoothDetector` implementation of the `BluetoothDetector` interface.  This core implementation uses the typical `BroadcastReceiver` paradigm to detect state changes to Bluetooth.

```Java
BluetoothDetector bluetoothDetector = new CoreBluetoothDetector(context);
Disposable enabledDetection;
Disposable capabilityDetection;

// Use the detector to detect when Bluetooth is disabled.
enabledDetection = bluetoothDetector
   .enabled()
   .filter(enabled -> !enabled)
   .subscribe(
       disabled -> {
         // Tell the user to turn on Bluetooth.
       }
   );

// Use the detector to detect if the user's device doesn't support Bluetooth.
capabilityDetection = bluetoothDetector
   .capability()
   .filter(capability -> capability == BluetoothDetector.Capability.Unsupported)
   .firstElement()
   .subscribe(
       unsupported ->{
         // Tell the user they are unable to use your feature.
       }
   );
```

Dispose of your subscriptions when you wish to stop detection.  This will shut down the internal broadcast receiver.

```Java
enabledDetection.dispose();
capabilityDetection.dispose();
```

Note that RxCentralBle is uninterested in permissions; though scanning for LE peripherals does require location permissions, that is outside the scope of problems the library seeks to solve.