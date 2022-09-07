


# decodeArray method







- @override

Uint8List decodeArray
([Decoder](../../package-fidl_fidl/Decoder-class.md) decoder, int count, int offset, int depth)

_<span class="feature override">override</span>_






## Implementation

```dart
@override
Uint8List decodeArray(Decoder decoder, int count, int offset, int depth) {
  return decoder.data.buffer.asUint8List(offset, count);
}
```







