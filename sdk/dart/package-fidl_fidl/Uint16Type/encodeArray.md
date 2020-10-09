
# encodeArray method


- @[override](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/override-constant.html)

void encodeArray
([Encoder](../../package-fidl_fidl/Encoder-class.md) encoder, [List](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/List-class.html)&lt;[int](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/int-class.html)> value, [int](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/int-class.html) offset)
_override_


## Implementation

```dart
@override
void encodeArray(Encoder encoder, List<int> value, int offset) {
  _copyUint16(encoder.data, value, offset);
}
```


