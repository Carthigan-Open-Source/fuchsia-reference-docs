
# decode method

    *<Null safety>*

- @override

[InterfaceRequest](../../package-fidl_fidl/InterfaceRequest-class.md)&lt;T>? decode
([Decoder](../../package-fidl_fidl/Decoder-class.md) decoder, int offset, int depth)
_override_


## Implementation

```dart
@override
InterfaceRequest<T>? decode(Decoder decoder, int offset, int depth) {
  final Handle? handle = _decodeNullableHandle(
      decoder, offset, ZX.OBJ_TYPE_CHANNEL, ZX.DEFAULT_CHANNEL_RIGHTS);
  return handle == null ? null : InterfaceRequest<T>(Channel(handle));
}
```


