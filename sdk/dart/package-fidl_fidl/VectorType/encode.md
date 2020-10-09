
# encode method


- @[override](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/override-constant.html)

void encode
([Encoder](../../package-fidl_fidl/Encoder-class.md) encoder, T value, [int](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/int-class.html) offset)
_override_


## Implementation

```dart
@override
void encode(Encoder encoder, T value, int offset) {
  validate(value);
  if (value == null) {
    encoder
      ..encodeUint64(0, offset) // count
      ..encodeUint64(kAllocAbsent, offset + 8); // data
  } else {
    final int count = value.length;
    encoder
      ..encodeUint64(count, offset) // count
      ..encodeUint64(kAllocPresent, offset + 8); // data
    int childOffset =
        encoder.alloc(count * element.encodingInlineSize(encoder));
    element.encodeArray(encoder, value, childOffset);
  }
}
```


