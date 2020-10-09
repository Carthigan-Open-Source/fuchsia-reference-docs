
# encode method


- @[override](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/override-constant.html)

void encode
([Encoder](../../package-fidl_fidl/Encoder-class.md) encoder, [bool](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/bool-class.html) value, [int](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/int-class.html) offset)
_override_


## Implementation

```dart
@override
void encode(Encoder encoder, bool value, int offset) {
  encoder.encodeBool(value, offset);
}
```


