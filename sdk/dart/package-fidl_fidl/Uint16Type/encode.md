
# encode method


- @override

void encode
([Encoder](../../package-fidl_fidl/Encoder-class.md) encoder, [int](https://api.dart.dev/dev/2.10.0-79.0.dev/dart-core/int-class.html) value, [int](https://api.dart.dev/dev/2.10.0-79.0.dev/dart-core/int-class.html) offset)
_override_


## Implementation

```dart
@override
void encode(Encoder encoder, int value, int offset) {
  encoder.encodeUint16(value, offset);
}
```


