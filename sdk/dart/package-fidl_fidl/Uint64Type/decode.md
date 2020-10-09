
# decode method


- @[override](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/override-constant.html)

[int](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/int-class.html) decode
([Decoder](../../package-fidl_fidl/Decoder-class.md) decoder, [int](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/int-class.html) offset)
_override_


## Implementation

```dart
@override
int decode(Decoder decoder, int offset) => decoder.decodeUint64(offset);
```


