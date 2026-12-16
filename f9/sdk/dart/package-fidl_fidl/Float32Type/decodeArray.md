


# decodeArray method







- @override

Float32List decodeArray
([Decoder](../../package-fidl_fidl/Decoder-class.md) decoder, int count, int offset, int depth)

_<span class="feature override">override</span>_






## Implementation

```dart
@override
Float32List decodeArray(Decoder decoder, int count, int offset, int depth) {
  return decoder.data.buffer.asFloat32List(offset, count);
}
```







