
# decode method

    *<Null safety>*

- @override

[InterfaceHandle](../../package-fidl_fidl/InterfaceHandle-class.md)&lt;T>? decode
([Decoder](../../package-fidl_fidl/Decoder-class.md) decoder, int offset, int depth)
_override_


## Implementation

```dart
@override
InterfaceHandle<T>? decode(Decoder decoder, int offset, int depth) {
  final Handle? handle = _decodeNullableHandle(decoder, offset);
  return handle == null ? null : InterfaceHandle<T>(Channel(handle));
}
```


