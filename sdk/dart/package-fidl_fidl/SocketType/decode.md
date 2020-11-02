
# decode method

    *<Null safety>*

- @override

[Socket](../../zircon/Socket-class.md) decode
([Decoder](../../package-fidl_fidl/Decoder-class.md) decoder, int offset)
_override_


## Implementation

```dart
@override
Socket decode(Decoder decoder, int offset) =>
    Socket(_decodeHandle(decoder, offset, nullable));
```


