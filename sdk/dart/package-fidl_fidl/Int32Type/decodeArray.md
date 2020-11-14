
# decodeArray method

    *<Null safety>*

- @override

Int32List decodeArray
([Decoder](../../package-fidl_fidl/Decoder-class.md) decoder, int count, int offset)
_override_


## Implementation

```dart
@override
Int32List decodeArray(Decoder decoder, int count, int offset) {
  return decoder.data.buffer.asInt32List(offset, count);
}
```


