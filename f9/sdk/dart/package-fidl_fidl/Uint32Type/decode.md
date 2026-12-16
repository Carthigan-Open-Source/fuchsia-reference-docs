


# decode method







- @override

int decode
([Decoder](../../package-fidl_fidl/Decoder-class.md) decoder, int offset, int depth)

_<span class="feature override">override</span>_






## Implementation

```dart
@override
int decode(Decoder decoder, int offset, int depth) =>
    decoder.decodeUint32(offset);
```







