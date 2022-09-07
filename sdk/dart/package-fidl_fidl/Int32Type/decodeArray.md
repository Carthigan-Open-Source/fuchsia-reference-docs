


# decodeArray method







- @override

Int32List decodeArray
([Decoder](../../package-fidl_fidl/Decoder-class.md) decoder, int count, int offset, int depth)

_<span class="feature override">override</span>_






## Implementation

```dart
@override
Int32List decodeArray(Decoder decoder, int count, int offset, int depth) {
  return decoder.data.buffer.asInt32List(offset, count);
}
```







