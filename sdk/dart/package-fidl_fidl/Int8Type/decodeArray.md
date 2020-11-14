
# decodeArray method

    *<Null safety>*

- @override

Int8List decodeArray
([Decoder](../../package-fidl_fidl/Decoder-class.md) decoder, int count, int offset)
_override_


## Implementation

```dart
@override
Int8List decodeArray(Decoder decoder, int count, int offset) {
  return decoder.data.buffer.asInt8List(offset, count);
}
```


