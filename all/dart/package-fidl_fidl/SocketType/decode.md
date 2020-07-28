
# decode method


- @override

[Socket](../../zircon/Socket-class.md) decode
([Decoder](../../package-fidl_fidl/Decoder-class.md) decoder, [int](https://api.dart.dev/dev/2.10.0-0.0.dev/dart-core/int-class.html) offset)
_override_


## Implementation

```dart
@override
Socket decode(Decoder decoder, int offset) =&gt;
    Socket(_decodeHandle(decoder, offset, nullable));
```


