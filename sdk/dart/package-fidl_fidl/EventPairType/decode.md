
# decode method

    *<Null safety>*

- @override

[EventPair](../../zircon/EventPair-class.md) decode
([Decoder](../../package-fidl_fidl/Decoder-class.md) decoder, int offset)
_override_


## Implementation

```dart
@override
EventPair decode(Decoder decoder, int offset) =>
    EventPair(_decodeHandle(decoder, offset, nullable));
```


