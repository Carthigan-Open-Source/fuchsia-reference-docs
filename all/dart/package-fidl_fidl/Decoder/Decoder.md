
# Decoder constructor

    *<Null safety>*



Decoder([IncomingMessage](../../package-fidl_fidl/IncomingMessage-class.md) message)


## Implementation

```dart
Decoder(IncomingMessage message)
    : data = message.data,
      handleInfos = message.handleInfos;
```


