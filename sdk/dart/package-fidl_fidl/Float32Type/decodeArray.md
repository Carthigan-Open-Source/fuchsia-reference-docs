
# decodeArray method


- @[override](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/override-constant.html)

[List](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/List-class.html)&lt;[double](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/double-class.html)> decodeArray
([Decoder](../../package-fidl_fidl/Decoder-class.md) decoder, [int](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/int-class.html) count, [int](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/int-class.html) offset)
_override_


## Implementation

```dart
@override
List<double> decodeArray(Decoder decoder, int count, int offset) {
  return decoder.data.buffer.asFloat32List(offset, count);
}
```


