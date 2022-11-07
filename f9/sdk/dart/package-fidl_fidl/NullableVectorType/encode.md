


# encode method







- @override

void encode
([Encoder](../../package-fidl_fidl/Encoder-class.md) encoder, Iterable&lt;T> value, int offset, int depth)

_<span class="feature override">override</span>_






## Implementation

```dart
@override
void encode(Encoder encoder, Iterable<T>? value, int offset, int depth) {
  if (value == null) {
    _encodeNullVector(encoder, offset);
  } else {
    _encodeVector(encoder, element, value, offset, depth, maybeElementCount);
  }
}
```







