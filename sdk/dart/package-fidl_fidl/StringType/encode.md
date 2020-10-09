
# encode method


- @[override](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/override-constant.html)

void encode
([Encoder](../../package-fidl_fidl/Encoder-class.md) encoder, [String](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/String-class.html) value, [int](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/int-class.html) offset)
_override_


## Implementation

```dart
@override
void encode(Encoder encoder, String value, int offset) {
  validate(value);
  if (value == null) {
    encoder
      ..encodeUint64(0, offset) // size
      ..encodeUint64(kAllocAbsent, offset + 8); // data
    return null;
  }
  final bytes = Utf8Encoder().convert(value);
  final int size = bytes.length;
  encoder
    ..encodeUint64(size, offset) // size
    ..encodeUint64(kAllocPresent, offset + 8); // data
  int childOffset = encoder.alloc(size);
  _copyUint8(encoder.data, bytes, childOffset);
}
```


