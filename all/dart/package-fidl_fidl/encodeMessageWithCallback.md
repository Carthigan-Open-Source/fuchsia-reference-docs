
# encodeMessageWithCallback function

    *<Null safety>*


void encodeMessageWithCallback
([Encoder](../package-fidl_fidl/Encoder-class.md) encoder, int inlineSize, dynamic f())


## Implementation

```dart
void encodeMessageWithCallback(Encoder encoder, int inlineSize, Function() f) {
  encoder.alloc(inlineSize);
  f();
  encoder.allocComplete();
  _validateEncoding(encoder);
}
```


