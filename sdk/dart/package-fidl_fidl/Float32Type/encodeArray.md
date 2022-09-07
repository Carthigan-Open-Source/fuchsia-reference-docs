


# encodeArray method







- @override

void encodeArray
([Encoder](../../package-fidl_fidl/Encoder-class.md) encoder, Iterable&lt;double> value, int offset, int depth)

_<span class="feature override">override</span>_






## Implementation

```dart
@override
void encodeArray(
    Encoder encoder, Iterable<double> value, int offset, int depth) {
  _copyFloat32(encoder.data, value, offset);
}
```







