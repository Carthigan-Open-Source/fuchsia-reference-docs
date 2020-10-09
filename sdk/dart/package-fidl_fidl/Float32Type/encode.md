
# encode method


- @[override](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/override-constant.html)

void encode
([Encoder](../../package-fidl_fidl/Encoder-class.md) encoder, [double](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/double-class.html) value, [int](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/int-class.html) offset)
_override_


## Implementation

```dart
@override
void encode(Encoder encoder, double value, int offset) {
  encoder.encodeFloat32(value, offset);
}
```


