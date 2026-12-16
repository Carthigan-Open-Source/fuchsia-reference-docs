


# decode method







- @override

[InterfaceHandle](../../package-fidl_fidl/InterfaceHandle-class.md)&lt;T> decode
([Decoder](../../package-fidl_fidl/Decoder-class.md) decoder, int offset, int depth)

_<span class="feature override">override</span>_






## Implementation

```dart
@override
InterfaceHandle<T>? decode(Decoder decoder, int offset, int depth) {
  final Handle? handle = _decodeNullableHandle(
      decoder, offset, ZX.OBJ_TYPE_CHANNEL, ZX.DEFAULT_CHANNEL_RIGHTS);
  return handle == null ? null : InterfaceHandle<T>(Channel(handle));
}
```







