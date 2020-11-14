
# decodeArray method

    *<Null safety>*

- @override

List&lt;T> decodeArray
([Decoder](../../package-fidl_fidl/Decoder-class.md) decoder, int count, int offset)
_override_


## Implementation

```dart
@override
List<T> decodeArray(Decoder decoder, int count, int offset) =>
    List<T>.generate(count,
        (int i) => decode(decoder, offset + i * decodingInlineSize(decoder)));
```


