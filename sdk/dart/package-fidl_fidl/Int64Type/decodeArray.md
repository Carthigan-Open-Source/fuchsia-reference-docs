


# decodeArray method







- @override

Int64List decodeArray
([Decoder](../../package-fidl_fidl/Decoder-class.md) decoder, int count, int offset, int depth)

_<span class="feature override">override</span>_






## Implementation

```dart
@override
Int64List decodeArray(Decoder decoder, int count, int offset, int depth) {
  return decoder.data.buffer.asInt64List(offset, count);
}
```







