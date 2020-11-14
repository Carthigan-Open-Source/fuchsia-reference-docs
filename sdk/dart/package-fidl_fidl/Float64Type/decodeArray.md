
# decodeArray method

    *<Null safety>*

- @override

Float64List decodeArray
([Decoder](../../package-fidl_fidl/Decoder-class.md) decoder, int count, int offset)
_override_


## Implementation

```dart
@override
Float64List decodeArray(Decoder decoder, int count, int offset) {
  return decoder.data.buffer.asFloat64List(offset, count);
}
```


