
# decode method

    *<Null safety>*

- @override

I decode
([Decoder](../../package-fidl_fidl/Decoder-class.md) decoder, int offset)
_override_


## Implementation

```dart
@override
I decode(Decoder decoder, int offset) {
  I? value = _decodeVector<T, I>(decoder, element, offset, maybeElementCount);
  if (value == null) {
    throw _notNullable;
  }
  return value;
}
```


