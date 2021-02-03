
# decodeArray method

    *<Null safety>*

- @override

Uint16List decodeArray
([Decoder](../../package-fidl_fidl/Decoder-class.md) decoder, int count, int offset, int depth)
_override_


## Implementation

```dart
@override
Uint16List decodeArray(Decoder decoder, int count, int offset, int depth) {
  return decoder.data.buffer.asUint16List(offset, count);
}
```


