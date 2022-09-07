


# decodeArray method







- @override

Int8List decodeArray
([Decoder](../../package-fidl_fidl/Decoder-class.md) decoder, int count, int offset, int depth)

_<span class="feature override">override</span>_






## Implementation

```dart
@override
Int8List decodeArray(Decoder decoder, int count, int offset, int depth) {
  return decoder.data.buffer.asInt8List(offset, count);
}
```







