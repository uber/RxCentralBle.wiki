RxCentralBle provides a Scanner implementation that is fully compliant with Android 7 & 8 limitations.  A Scanner can be shared across an entire application, and the Scanner will take care to ensure long running scans are periodically restarted and will also ensure rapid cycling of scanning is throttled.  

```Java
// Retrieve a scanner appropriate for your Android version
Scanner scanner = new CoreScannerFactory.produce();
Disposable scan1;
Disposable scan2;

// Start scanning for two different use cases.
scan1 = scanner
   .scan()
   .subscribe(scanData -> {});

scan2 = scanner
   .scan()
   .subscribe(scanData -> {});

// Scanning continues as long as there is one active subscription.
scan1.dispose();

// The scanner releases scanning resources once all scanning is disposed.
scan2.dispose();
```

```Java
Scanner scanner = new CoreScannerFactory.produce();
Disposable scan1;

// Stopping and starting scanning in a rapid cycle is automatically throttled.
scan1 = scanner
   .scan()
   .subscribe(scanData -> {});

scan1.dispose();

scan1 = scanner
   .scan()
   .subscribe(scanData -> {});

scan1.dispose();

scan1 = scanner
   .scan()
   .subscribe(scanData -> {});

scan1.dispose();

scan1 = scanner
   .scan()
   .subscribe(scanData -> {});

scan1.dispose();

// This scan operation may take several seconds to trigger since rapid cycling is throttled.
scan1 = scanner
   .scan()
   .subscribe(scanData -> {});
```