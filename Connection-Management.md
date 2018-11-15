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

You can also perform a set of operations before injecting the GattIO into the GattManager.  For example, perhaps there is a requirement to register for notifications prior to running other operations on a peripheral:

```
// Connect to a peripheral where notifications must be registered prior to running other operations.
connectionManager
  .connect(scanMatcher, DEFAULT_SCAN_TIMEOUT, DEFAULT_CONNECTION_TIMEOUT)
  .switchMapSingle(
          gattIO ->
                  new RegisterNotification(
                          SVC_UUID,
                          READ_CHR_UUID,
                          5000)
                  .executeWithResult(gattIO)
                  .flatMap(irrelevant -> Single.just(gattIO)))
  .switchMapSingle(
          gattIO ->
                  new RegisterNotification(
                          SVC_UUID,
                          DATA_CHR_UUID,
                          5000)
                  .executeWithResult(gattIO)
                  .flatMap(irrelevant -> Single.just(gattIO)))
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
          // Give your GattManager the latest connected GattIO.
          gattManager.setGattIO(gattIO);
        },
        error -> {
          // Unexpected error.
        };
```