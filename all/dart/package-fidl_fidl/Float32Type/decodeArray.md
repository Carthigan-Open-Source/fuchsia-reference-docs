
# decodeArray method

    *<Null safety>*

- @override

Float32List decodeArray
([Decoder](../../package-fidl_fidl/Decoder-class.md) decoder, int count, int offset, int depth)
_override_


## Implementation

```dart
@override
Float32List decodeArray(Decoder decoder, int count, int offset, int depth) {
  return decoder.data.buffer.asFloat32List(offset, count);
}
```


