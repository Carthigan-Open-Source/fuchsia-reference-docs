
# decodeArray method

    *<Null safety>*


List&lt;T> decodeArray
([Decoder](../../package-fidl_fidl/Decoder-class.md) decoder, int count, int offset)



## Implementation

```dart
List<T> decodeArray(Decoder decoder, int count, int offset) {
  final List<T> list = List<T>(count);
  for (int i = 0; i < count; ++i) {
    list[i] = decode(decoder, offset + i * decodingInlineSize(decoder));
  }
  return list;
}
```


