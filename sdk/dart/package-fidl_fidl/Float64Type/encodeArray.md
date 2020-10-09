
# encodeArray method


- @[override](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/override-constant.html)

void encodeArray
([Encoder](../../package-fidl_fidl/Encoder-class.md) encoder, [List](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/List-class.html)&lt;[double](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/double-class.html)> value, [int](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/int-class.html) offset)
_override_


## Implementation

```dart
@override
void encodeArray(Encoder encoder, List<double> value, int offset) {
  _copyFloat64(encoder.data, value, offset);
}
```


