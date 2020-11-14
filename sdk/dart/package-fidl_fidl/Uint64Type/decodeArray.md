
# decodeArray method

    *<Null safety>*

- @override

Uint64List decodeArray
([Decoder](../../package-fidl_fidl/Decoder-class.md) decoder, int count, int offset)
_override_


## Implementation

```dart
@override
Uint64List decodeArray(Decoder decoder, int count, int offset) {
  return decoder.data.buffer.asUint64List(offset, count);
}
```


