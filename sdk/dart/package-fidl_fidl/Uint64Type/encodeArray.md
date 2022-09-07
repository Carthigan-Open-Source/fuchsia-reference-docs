


# encodeArray method







- @override

void encodeArray
([Encoder](../../package-fidl_fidl/Encoder-class.md) encoder, Iterable&lt;int> value, int offset, int depth)

_<span class="feature override">override</span>_






## Implementation

```dart
@override
void encodeArray(
    Encoder encoder, Iterable<int> value, int offset, int depth) {
  _copyUint64(encoder.data, value, offset);
}
```







