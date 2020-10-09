
# decode method


- @[override](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/override-constant.html)

T decode
([Decoder](../../package-fidl_fidl/Decoder-class.md) decoder, [int](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/int-class.html) base)
_override_


## Implementation

```dart
@override
T decode(Decoder decoder, int base) {
  return type.decode(decoder, base + offset);
}
```


