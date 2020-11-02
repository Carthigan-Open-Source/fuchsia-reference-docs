
# decode method

    *<Null safety>*

- @override

[InterfaceHandle](../../package-fidl_fidl/InterfaceHandle-class.md)&lt;T> decode
([Decoder](../../package-fidl_fidl/Decoder-class.md) decoder, int offset)
_override_


## Implementation

```dart
@override
InterfaceHandle<T> decode(Decoder decoder, int offset) {
  final Handle handle = _decodeHandle(decoder, offset, nullable);
  return InterfaceHandle<T>(handle.isValid ? Channel(handle) : null);
}
```


