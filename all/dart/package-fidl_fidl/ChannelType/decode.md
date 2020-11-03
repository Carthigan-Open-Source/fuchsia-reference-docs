
# decode method

    *<Null safety>*

- @override

[Channel](../../zircon/Channel-class.md) decode
([Decoder](../../package-fidl_fidl/Decoder-class.md) decoder, int offset)
_override_


## Implementation

```dart
@override
Channel decode(Decoder decoder, int offset) =>
    Channel(_decodeHandle(decoder, offset, nullable));
```


