
# encodeArray method

    *<Null safety>*


void encodeArray
([Encoder](../../package-fidl_fidl/Encoder-class.md) encoder, List&lt;T> value, int offset)



## Implementation

```dart
void encodeArray(Encoder encoder, List<T> value, int offset) {
  final int count = value.length;
  final int stride = encodingInlineSize(encoder);
  for (int i = 0; i < count; ++i) {
    encode(encoder, value[i], offset + i * stride);
  }
}
```


