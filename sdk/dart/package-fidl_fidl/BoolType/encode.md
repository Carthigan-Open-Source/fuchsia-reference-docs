
# encode method


- @override

void encode
([Encoder](../../package-fidl_fidl/Encoder-class.md) encoder, [bool](https://api.dart.dev/dev/2.10.0-79.0.dev/dart-core/bool-class.html) value, [int](https://api.dart.dev/dev/2.10.0-79.0.dev/dart-core/int-class.html) offset)
_override_


## Implementation

```dart
@override
void encode(Encoder encoder, bool value, int offset) {
  encoder.encodeBool(value, offset);
}
```


