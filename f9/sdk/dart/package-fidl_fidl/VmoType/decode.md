


# decode method







- @override

[Vmo](../../zircon/Vmo-class.md) decode
([Decoder](../../package-fidl_fidl/Decoder-class.md) decoder, int offset, int depth)

_<span class="feature inherited">inherited</span>_






## Implementation

```dart
@override
W decode(Decoder decoder, int offset, int depth) =>
    wrap(_decodeHandle(decoder, offset, objectType, rights));
```







