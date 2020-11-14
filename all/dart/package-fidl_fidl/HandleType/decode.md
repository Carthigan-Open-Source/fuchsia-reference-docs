
# decode method

    *<Null safety>*

- @override

[Handle](../../zircon/Handle-class.md) decode
([Decoder](../../package-fidl_fidl/Decoder-class.md) decoder, int offset)
_inherited_


## Implementation

```dart
@override
W decode(Decoder decoder, int offset) => wrap(_decodeHandle(decoder, offset));
```


