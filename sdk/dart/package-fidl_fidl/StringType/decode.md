
# decode method

    *<Null safety>*

- @override

String decode
([Decoder](../../package-fidl_fidl/Decoder-class.md) decoder, int offset)
_override_


## Implementation

```dart
@override
String decode(Decoder decoder, int offset) {
  String? value = _decodeString(decoder, offset);
  if (value == null) {
    throw _notNullable;
  }
  _throwIfExceedsLimit(value.length, maybeElementCount);
  return value;
}
```


