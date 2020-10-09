
# decode method


- @[override](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/override-constant.html)

[Socket](../../zircon/Socket-class.md) decode
([Decoder](../../package-fidl_fidl/Decoder-class.md) decoder, [int](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/int-class.html) offset)
_override_


## Implementation

```dart
@override
Socket decode(Decoder decoder, int offset) =>
    Socket(_decodeHandle(decoder, offset, nullable));
```


