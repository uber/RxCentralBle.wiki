Notification Preprocessors allow you to preprocess incoming notifications before emitting these to observers. This is useful in any scenario where the raw bytes from the notification need to be demarcated or otherwise aggregated prior to further processing.

Preprocessors are set on the GattIO when registering for notifications:

```
GattIO gattIO;
UUID svc;
UUID chr;
GattIO.Preprocessor preprocessor;

gattIO.registerNotification(svc, chr, preprocessor);
```

Now, if you observe notifications on the characteristic, the bytes received will have run through the specified preprocessor.

```
gattIO
  .notifications(svc)
  .subscribe(bytes -> { 
    // bytes contains non-null output from the preprocessor.
  });
```

Consider a protocol where every notification contains a header byte.  If this header byte is 0xFF, it indicates this notification is the final packet of a larger transmission.  The following preprocessor would aggregate bytes from these notifications and return the aggregated bytes once the terminal header is found:

```
GattIO.Preprocessor notificationsPreprocessor =
   new GattIO.Preprocessor() {

     private ByteArrayOutputStream buffer = new ByteArrayOutputStream();

     @Override
     public synchronized byte[] process(byte[] bytes) {
       if (bytes.length > 1) {
         buffer.write(Arrays.copyOfRange(bytes, 1, bytes.length));
       }

       if ((bytes[0] & 0xFF) == 0xFF) {
         byte[] processed = buffer.toByteArray();
         buffer.reset();
         return processed;
       } else {
         return null;
       }
     }
   };
```
