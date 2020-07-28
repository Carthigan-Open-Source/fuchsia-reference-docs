
# decodeArray method



[List](https://api.dart.dev/dev/2.10.0-0.0.dev/dart-core/List-class.html)&lt;T> decodeArray
([Decoder](../../package-fidl_fidl/Decoder-class.md) decoder, [int](https://api.dart.dev/dev/2.10.0-0.0.dev/dart-core/int-class.html) count, [int](https://api.dart.dev/dev/2.10.0-0.0.dev/dart-core/int-class.html) offset)



## Implementation

```dart
List&lt;T&gt; decodeArray(Decoder decoder, int count, int offset) {
  final List&lt;T&gt; list = List&lt;T&gt;(count);
  for (int i = 0; i &lt; count; ++i) {
    list[i] = decode(decoder, offset + i * decodingInlineSize(decoder));
  }
  return list;
}
```


