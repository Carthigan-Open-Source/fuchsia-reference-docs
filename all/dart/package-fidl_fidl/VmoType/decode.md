
# decode method


- @override

[Vmo](../../zircon/Vmo-class.md) decode
([Decoder](../../package-fidl_fidl/Decoder-class.md) decoder, [int](https://api.dart.dev/dev/2.10.0-0.0.dev/dart-core/int-class.html) offset)
_override_


## Implementation

```dart
@override
Vmo decode(Decoder decoder, int offset) =&gt;
    Vmo(_decodeHandle(decoder, offset, nullable));
```


