Scanners are used to scan for peripheral advertisements and return the advertised data.  Scanner defines a single observable that emits AdvertisingData as peripherals are discovered that match the logic defined by the supplied ScanMatcher.

The ScanMatcher is used to process each advertisement that is found and check it against the supplied logic.  The following example matches any advertisement that has the specified service:

```Java
public class ServiceScanMatcher implements ScanMatcher {

  private final UUID svc;

  public ServiceScanMatcher(UUID svc) {
    this.svc = svc;
  }

  @Override
  public ObservableTransformer<ScanData, ScanData> match() {
    return scanDataStream -> 
      scanDataStream
        .filter(scanData -> scanData.hasService(svc));
  }

  @Override
  public boolean equals(Object o) {
    if (o != null && o instanceof ServiceScanMatcher) {
      ServiceScanMatcher other = (ServiceScanMatcher) o;
      return other.svc.equals(this.svc);
    }

    return false;
  }

  @Override
  public int hashCode() {
    return svc.hashCode();
  }
}
```
You can use a ScanMatcher directly against a Scanner by transforming the Scanner's scan stream:

```Java
Scanner scanner;
UUID svc = UUID.randomUUID();

ServiceScanMatcher svcMatcher = new ServiceScanMatcher(svc);
scanner.scan().compose(svcMatcher.match());
```

The CoreConnectionManager supplied by RxCentralBle will also use equality between ScanMatchers in the event a request to `connect()` is already underway.  If the ScanMatchers are equal, it will multicast the observable from the first call to `connect()`.  If they are inequal, the latest call to `connect()` will immediately emit an error.

```Java
CoreConnectionManager connectionManager;

UUID svc1 = UUID.randomUUID();
UUID svc2 = UUID.randomUUID();

ServiceScanMatcher firstSvcMatcher = new ServiceScanMatcher(svc1);
ServiceScanMatcher secondSvcMatcher = new ServiceScanMatcher(svc2);

connectionManager.connect(firstSvcMatcher,...).subscribe();

// This will return a multicasted observable from the first call to connect().
connectionManager.connect(firstSvcMatcher,...).subscribe();

// This will return an Observable.error of a CONNECTION_IN_PROGRESS ConnectionError.
connectionManager.connect(secondSvcMatcher,...).subscribe();
```
