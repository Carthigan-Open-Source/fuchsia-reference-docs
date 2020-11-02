
# Message.fromReadResult constructor

    *<Null safety>*



Message.fromReadResult([ReadResult](../../zircon/ReadResult-class.md) result)


## Implementation

```dart
Message.fromReadResult(ReadResult result)
    : data = result.bytes,
      handles = result.handles,
      assert(result.status == ZX.OK);
```


