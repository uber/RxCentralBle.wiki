The PeripheralManager provides a serial FIFO queue for performing Peripheral Operations.  Inject a connected Peripheral into your PeripheralManager, then queue operations and subscribe to execute:

```Java 
PeripheralManager peripheralManager;
Write write;
Disposable queued;

// Queue a write operaiton.
queued = peripheralManager
  .queueOperation(write)
  .subscribe(
       irrelevant -> {
         // Write was successful.
       },
       error -> {
         // Write failed.
       });
```

Dispose of your subscription to dequeue (i.e. cancel).  

```Java       
// Cancel the write operation if it hasn't begun execution.
queued.dispose();
```

The PeripheralManager is thread safe, so multiple consuming threads can queue operations and they will be reliably executed in the order they are subscribed.  Operations may be retried via `retry` operations on the queued `Observable`.

```Java 
Write write1;
Write write2;
Write write3;

// Each time the GattManager reports that it is connected, write some data to the peripheral.
peripheralManager
  .connected()
  .distinctUntilChanged()
  .filter(connected -> connected)
  .switchMapSingle(connected -> peripheralManager.queueOperation(write1))
  .switchMapSingle(
       irrelevant ->
           // Retry individual operations...
           peripheralManager.queueOperation(write2).retry(2))
  .switchMapSingle(irrelevant -> peripheralManager.queueOperation(write3))
  .retry(2) // ...or retry an entire stream.
  .subscribe(
       irrelevant -> {
         // All operations completed successfully.
       },
       error -> {
         // Despite our retries the stream has failed.
       });

```