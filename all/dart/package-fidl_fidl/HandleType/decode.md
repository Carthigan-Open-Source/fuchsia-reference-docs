
# decode method


- @override

[Handle](../../zircon/Handle-class.md) decode
([Decoder](../../package-fidl_fidl/Decoder-class.md) decoder, [int](https://api.dart.dev/dev/2.10.0-79.0.dev/dart-core/int-class.html) offset)
_override_


## Implementation

```dart
@override
Handle decode(Decoder decoder, int offset) =>
    _decodeHandle(decoder, offset, nullable);
```


