After injecting the latest connected GattIO into your GattManager, you can then queue operations and the GattManager will ensure these are executed in a serial FIFO fashion.  The GattManager is thread sa

``` 
Write write1;
Write write2;
Write write3;

// Each time the GattManager reports that it is newly connected, write some data to the peripheral.
gattManager
  .connected()
  .distinctUntilChanged()
  .filter(connected -> connected)
  .switchMapSingle(connected -> gattManager.queueOperation(write1))
  .switchMapSingle(
       irrelevant ->
           // Retry individual operations...
           gattManager.queueOperation(write2).retry(2))
  .switchMapSingle(irrelevant -> gattManager.queueOperation(write3))
  .retry(2) // ...or retry an entire stream.
  .subscribe(
       irrelevant -> {
         // All operations completed successfully.
       },
       error -> {
         // No bueno, despite our retries the stream has failed.
       });

```