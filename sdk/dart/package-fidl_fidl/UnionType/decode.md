
# decode method

    *<Null safety>*

- @override

T decode
([Decoder](../../package-fidl_fidl/Decoder-class.md) decoder, int offset)
_override_


## Implementation

```dart
@override
T decode(Decoder decoder, int offset) {
  T? value = _decodeUnion(decoder, offset, members, ctor, flexible, resource);
  if (value == null) {
    throw _notNullable;
  }
  return value;
}
```


