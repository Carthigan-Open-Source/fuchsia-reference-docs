
# decode method

    *<Null safety>*

- @override

[Socket](../../zircon/Socket-class.md)? decode
([Decoder](../../package-fidl_fidl/Decoder-class.md) decoder, int offset)
_inherited_


## Implementation

```dart
@override
W? decode(Decoder decoder, int offset) {
  final Handle? handle = _decodeNullableHandle(decoder, offset);
  return handle == null ? null : _base.wrap(handle);
}
```


