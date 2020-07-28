
# decode method


- @override

[Channel](../../zircon/Channel-class.md) decode
([Decoder](../../package-fidl_fidl/Decoder-class.md) decoder, [int](https://api.dart.dev/dev/2.10.0-0.0.dev/dart-core/int-class.html) offset)
_override_


## Implementation

```dart
@override
Channel decode(Decoder decoder, int offset) =&gt;
    Channel(_decodeHandle(decoder, offset, nullable));
```


