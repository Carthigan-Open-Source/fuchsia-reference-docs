
# decodeArray method

    *<Null safety>*

- @override

Uint32List decodeArray
([Decoder](../../package-fidl_fidl/Decoder-class.md) decoder, int count, int offset, int depth)
_override_


## Implementation

```dart
@override
Uint32List decodeArray(Decoder decoder, int count, int offset, int depth) {
  return decoder.data.buffer.asUint32List(offset, count);
}
```


