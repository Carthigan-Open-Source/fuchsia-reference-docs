
# decode method


- @[override](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/override-constant.html)

[InterfaceRequest](../../package-fidl_fidl/InterfaceRequest-class.md)&lt;T> decode
([Decoder](../../package-fidl_fidl/Decoder-class.md) decoder, [int](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/int-class.html) offset)
_override_


## Implementation

```dart
@override
InterfaceRequest<T> decode(Decoder decoder, int offset) {
  final Handle handle = _decodeHandle(decoder, offset, nullable);
  return InterfaceRequest<T>(handle.isValid ? Channel(handle) : null);
}
```


