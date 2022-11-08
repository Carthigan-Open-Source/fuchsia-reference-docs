


# encode method







- @override

void encode
([Encoder](../../package-fidl_fidl/Encoder-class.md) encoder, T value, int offset, int depth)

_override_






## Implementation

```dart
@override
void encode(Encoder encoder, T? value, int offset, int depth) {
  if (value == null) {
    encoder.encodeUint64(kAllocAbsent, offset);
  } else {
    encoder.encodeUint64(kAllocPresent, offset);
    int childOffset =
        encoder.alloc(element.inlineSize(encoder.wireFormat), depth);
    element.encode(encoder, value, childOffset, depth + 1);
  }
}
```







