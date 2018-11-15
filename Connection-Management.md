```
Scanner scanner;
AdvertisingData.Factory factory = new CoreAdvertisingData.Factory();
if (Build.VERSION.SDK_INT < Build.VERSION_CODES.LOLLIPOP) {
  scanner = new JellyBeanScanner(factory);
} else {
  scanner = new LollipopScanner(factory);
}

GattManager gattManager = new CoreGattManager();

ConnectionManager connectionManager = new CoreConnectionManager(this, bluetoothDetector, scanner,
        new CoreGattIO.Factory(), gattManager);

ScanMatcher scanMatcher = new CustomScanMatcher();

// Connect to a peripheral.  Retry each time a there is a ConnectionError, such as a disconnection.
connectionManager
  .connect(scanMatcher, DEFAULT_SCAN_TIMEOUT, DEFAULT_CONNECTION_TIMEOUT)
  .retryWhen(
         errors ->
             errors
                 .flatMap(
                   error -> {
                     if (error instanceof ConnectionError) {
                       return Observable.just(Irrelevant.INSTANCE);
                     }
  
                     throw Exceptions.propagate(error);
                   }
               )
  .subscribe(
        gattIO -> {
          // Inject the latest connected GattIO into your GattManager..
          gattManager.setGattIO(gattIO);
        },
        error -> {
          // Unexpected error.
        };
```