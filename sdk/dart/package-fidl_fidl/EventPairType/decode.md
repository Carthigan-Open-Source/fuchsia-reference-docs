
# decode method

    *<Null safety>*

- @override

[EventPair](../../zircon/EventPair-class.md) decode
([Decoder](../../package-fidl_fidl/Decoder-class.md) decoder, int offset, int depth)
_inherited_


## Implementation

```dart
@override
W decode(Decoder decoder, int offset, int depth) =>
    wrap(_decodeHandle(decoder, offset, objectType, rights));
```


