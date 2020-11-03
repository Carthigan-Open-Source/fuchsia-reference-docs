
# decode method

    *<Null safety>*

- @override

[Vmo](../../zircon/Vmo-class.md) decode
([Decoder](../../package-fidl_fidl/Decoder-class.md) decoder, int offset)
_override_


## Implementation

```dart
@override
Vmo decode(Decoder decoder, int offset) =>
    Vmo(_decodeHandle(decoder, offset, nullable));
```


