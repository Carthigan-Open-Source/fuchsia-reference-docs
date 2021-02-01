
# IncomingMessage.fromReadResult constructor

    *<Null safety>*



IncomingMessage.fromReadResult([ReadResult](../../zircon/ReadResult-class.md) result)


## Implementation

```dart
IncomingMessage.fromReadResult(ReadResult result)
    : assert(result.status == ZX.OK),
      super(result.bytes, result.handles);
```


