
# encodeArray method



void encodeArray
([Encoder](../../package-fidl_fidl/Encoder-class.md) encoder, [List](https://api.dart.dev/dev/2.10.0-0.0.dev/dart-core/List-class.html)&lt;T> value, [int](https://api.dart.dev/dev/2.10.0-0.0.dev/dart-core/int-class.html) offset)



## Implementation

```dart
void encodeArray(Encoder encoder, List&lt;T&gt; value, int offset) {
  final int count = value.length;
  final int stride = encodingInlineSize(encoder);
  for (int i = 0; i &lt; count; ++i) {
    encode(encoder, value[i], offset + i * stride);
  }
}
```


