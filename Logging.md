Logging is provided via RxCentralLogger.  Logging is focused on raw traffic with Android's Bluetooth LE APIs.

Subscribe to `logs()` with your desired logging level.

```
Disposable logStream = RxCentralLogger
                .logs(RxCentralLogger.LogLevel.DEBUG)
                .subscribe(message -> Log.d("MyTag", message));
```

Note that the logger only supports one subscriber at a time.