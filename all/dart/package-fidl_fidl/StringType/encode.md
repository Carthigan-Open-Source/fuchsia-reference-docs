
# encode method


- @override

void encode
([Encoder](../../package-fidl_fidl/Encoder-class.md) encoder, [String](https://api.dart.dev/dev/2.10.0-0.0.dev/dart-core/String-class.html) value, [int](https://api.dart.dev/dev/2.10.0-0.0.dev/dart-core/int-class.html) offset)
_override_


## Implementation

```dart
@override
void encode(Encoder encoder, String value, int offset) {
  validate(value);
  if (value == null) {
    encoder
      ..encodeUint64(0, offset) &#47;&#47; size
      ..encodeUint64(kAllocAbsent, offset + 8); &#47;&#47; data
    return null;
  }
  final bytes = Utf8Encoder().convert(value);
  final int size = bytes.length;
  encoder
    ..encodeUint64(size, offset) &#47;&#47; size
    ..encodeUint64(kAllocPresent, offset + 8); &#47;&#47; data
  int childOffset = encoder.alloc(size);
  _copyUint8(encoder.data, bytes, childOffset);
}
```


