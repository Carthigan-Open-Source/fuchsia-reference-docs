
# decode method


- @override

[InterfaceHandle](../../package-fidl_fidl/InterfaceHandle-class.md)&lt;T> decode
([Decoder](../../package-fidl_fidl/Decoder-class.md) decoder, [int](https://api.dart.dev/dev/2.10.0-0.0.dev/dart-core/int-class.html) offset)
_override_


## Implementation

```dart
@override
InterfaceHandle&lt;T&gt; decode(Decoder decoder, int offset) {
  final Handle handle = _decodeHandle(decoder, offset, nullable);
  return InterfaceHandle&lt;T&gt;(handle.isValid ? Channel(handle) : null);
}
```


