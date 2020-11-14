
# encodeArray method

    *<Null safety>*


void encodeArray
([Encoder](../../package-fidl_fidl/Encoder-class.md) encoder, Iterable&lt;T> value, int offset)



## Implementation

```dart
void encodeArray(Encoder encoder, Iterable<T> value, int offset) {
  int off = offset;
  final int stride = encodingInlineSize(encoder);
  for (final element in value) {
    encode(encoder, element, off);
    off += stride;
  }
}
```


