
# decode method

    *<Null safety>*

- @override

[Handle](../../zircon/Handle-class.md) decode
([Decoder](../../package-fidl_fidl/Decoder-class.md) decoder, int offset)
_override_


## Implementation

```dart
@override
Handle decode(Decoder decoder, int offset) =>
    _decodeHandle(decoder, offset, nullable);
```


