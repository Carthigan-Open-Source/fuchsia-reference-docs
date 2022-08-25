


# decodeArray method







- @override

List&lt;T> decodeArray
([Decoder](../../package-fidl_fidl/Decoder-class.md) decoder, int count, int offset, int depth)

_override_






## Implementation

```dart
@override
List<T> decodeArray(Decoder decoder, int count, int offset, int depth) =>
    List<T>.unmodifiable(Iterable<T>.generate(
        count,
        (int i) => decode(
            decoder, offset + i * inlineSize(decoder.wireFormat), depth)));
```







