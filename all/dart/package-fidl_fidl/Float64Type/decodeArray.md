
# decodeArray method

    *<Null safety>*

- @override

List&lt;double> decodeArray
([Decoder](../../package-fidl_fidl/Decoder-class.md) decoder, int count, int offset)
_override_


## Implementation

```dart
@override
List<double> decodeArray(Decoder decoder, int count, int offset) {
  return decoder.data.buffer.asFloat64List(offset, count);
}
```


