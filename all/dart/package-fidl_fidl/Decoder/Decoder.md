
# Decoder constructor

    *<Null safety>*



Decoder([Message](../../package-fidl_fidl/Message-class.md) message)


## Implementation

```dart
Decoder(Message message)
    : data = message.data,
      handles = message.handles;
```


