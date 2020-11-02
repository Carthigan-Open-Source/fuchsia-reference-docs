
# decodeArray method

    *<Null safety>*

- @override

List&lt;int> decodeArray
([Decoder](../../package-fidl_fidl/Decoder-class.md) decoder, int count, int offset)
_override_


## Implementation

```dart
@override
List<int> decodeArray(Decoder decoder, int count, int offset) {
  return decoder.data.buffer.asUint16List(offset, count);
}
```


