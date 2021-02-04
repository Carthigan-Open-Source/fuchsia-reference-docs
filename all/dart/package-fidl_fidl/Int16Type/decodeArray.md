
# decodeArray method

    *<Null safety>*

- @override

Int16List decodeArray
([Decoder](../../package-fidl_fidl/Decoder-class.md) decoder, int count, int offset, int depth)
_override_


## Implementation

```dart
@override
Int16List decodeArray(Decoder decoder, int count, int offset, int depth) {
  return decoder.data.buffer.asInt16List(offset, count);
}
```


