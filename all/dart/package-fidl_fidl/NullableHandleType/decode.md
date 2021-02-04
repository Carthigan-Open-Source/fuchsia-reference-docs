
# decode method

    *<Null safety>*

- @override

W? decode
([Decoder](../../package-fidl_fidl/Decoder-class.md) decoder, int offset, int depth)
_override_


## Implementation

```dart
@override
W? decode(Decoder decoder, int offset, int depth) {
  final Handle? handle = _decodeNullableHandle(decoder, offset);
  return handle == null ? null : _base.wrap(handle);
}
```


