
# encode method


- @override

void encode
([Encoder](../../package-fidl_fidl/Encoder-class.md) encoder, T value, [int](https://api.dart.dev/dev/2.10.0-0.0.dev/dart-core/int-class.html) offset)
_override_


## Implementation

```dart
@override
void encode(Encoder encoder, T value, int offset) {
  validate(value);
  if (value == null) {
    encoder
      ..encodeUint64(0, offset) &#47;&#47; count
      ..encodeUint64(kAllocAbsent, offset + 8); &#47;&#47; data
  } else {
    final int count = value.length;
    encoder
      ..encodeUint64(count, offset) &#47;&#47; count
      ..encodeUint64(kAllocPresent, offset + 8); &#47;&#47; data
    int childOffset =
        encoder.alloc(count * element.encodingInlineSize(encoder));
    element.encodeArray(encoder, value, childOffset);
  }
}
```


