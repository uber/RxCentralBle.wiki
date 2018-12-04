A GattOperation has two distinct parts - the `result` stream and the `execute` method.  To execute an operation, subscribe to the result stream and then call execute.  Typically you will use the `GattManager` to handle this process and ensure communication with `GattIO` is handled in a serial fashion, but you can still use a `GattOperation` without a `GattManager`:

```Java
GattOperation<T> gattOperation;
GattIO gattIO;

gattOperation
    .result()
    .subscribe(
        t -> { 
          // 
        },
        error -> { }
    );

gattOperation.execute(gattIO);

```

RxCentralBle provides a set of Core GattOperation implementations for the basic GATT functions to read, write, register for notifications, read RSSI, and request MTU.  

A special implementation called `AbstractWrite` automatically chunks a byte array for writing into chunks of MTU size and writes these in a one-by-one serial fashion.  Extend AbstractWrite and implement `postWrite` to do additional actions after the write completes - such as listening for a notification from the peripheral that your write was handled:

```Java
public class SetProperty extends AbstractWrite<Irrelevant> {

  public SetProperty(UUID svc, UUID chr, byte[] data, int timeoutMs) {
    super(svc, chr, data, timeoutMs);
  }

  @Override
  protected SingleTransformer<GattIO, Irrelevant> postWrite() {
    return gatt ->
            gatt.flatMapObservable(g -> g.notification(COMMAND_CHARACTERISTIC_UUID))
                    .filter(bytes -> {
                      // Filter notifications, looking for a notification that your property was successfully set.
                    })
                    .map(bytes -> Irrelevant.INSTANCE)
                    .firstOrError();
  }
}
```

### Retrying Operations
Note that calling retry on a `result` stream has no effect.  `execute` must be called again.  GattManager handles this for you, but in special cases, you can use `executeWithResult` to produce a combined stream that may be retried.