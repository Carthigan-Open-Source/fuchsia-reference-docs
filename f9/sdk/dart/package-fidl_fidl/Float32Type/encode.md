


# encode method







- @override

void encode
([Encoder](../../package-fidl_fidl/Encoder-class.md) encoder, double value, int offset, int depth)

_<span class="feature override">override</span>_






## Implementation

```dart
@override
void encode(Encoder encoder, double value, int offset, int depth) {
  encoder.encodeFloat32(value, offset);
}
```







