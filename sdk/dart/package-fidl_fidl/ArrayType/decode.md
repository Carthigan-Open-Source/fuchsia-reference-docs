


# decode method







- @override

I decode
([Decoder](../../package-fidl_fidl/Decoder-class.md) decoder, int offset, int depth)

_<span class="feature override">override</span>_






## Implementation

```dart
@override
I decode(Decoder decoder, int offset, int depth) =>
    element.decodeArray(decoder, elementCount, offset, depth);
```







