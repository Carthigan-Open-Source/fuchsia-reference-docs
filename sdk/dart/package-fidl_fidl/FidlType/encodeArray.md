
# encodeArray method

    *<Null safety>*


void encodeArray
([Encoder](../../package-fidl_fidl/Encoder-class.md) encoder, Iterable&lt;T> value, int offset, int depth)



## Implementation

```dart
void encodeArray(Encoder encoder, Iterable<T> value, int offset, int depth) {
  int off = offset;
  final int stride = encodingInlineSize();
  for (final element in value) {
    encode(encoder, element, off, depth);
    off += stride;
  }
}
```


