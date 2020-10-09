
# decodeArray method



[List](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/List-class.html)&lt;T> decodeArray
([Decoder](../../package-fidl_fidl/Decoder-class.md) decoder, [int](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/int-class.html) count, [int](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/int-class.html) offset)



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


