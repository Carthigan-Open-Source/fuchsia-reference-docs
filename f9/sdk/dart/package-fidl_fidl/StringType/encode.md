


# encode method







- @override

void encode
([Encoder](../../package-fidl_fidl/Encoder-class.md) encoder, String value, int offset, int depth)

_<span class="feature override">override</span>_






## Implementation

```dart
@override
void encode(Encoder encoder, String value, int offset, int depth) {
  _encodeString(encoder, value, offset, depth, maybeElementCount);
}
```







