


# decode method







- @override

double decode
([Decoder](../../package-fidl_fidl/Decoder-class.md) decoder, int offset, int depth)

_<span class="feature override">override</span>_






## Implementation

```dart
@override
double decode(Decoder decoder, int offset, int depth) =>
    decoder.decodeFloat64(offset);
```







