


# decodeObject method








T decodeObject
([Decoder](../../package-fidl_fidl/Decoder-class.md) decoder, int offset, int inlineSize, int depth)








## Implementation

```dart
T decodeObject(Decoder decoder, int offset, int inlineSize, int depth) {
  T decoded = decode(decoder, offset, depth);
  final int padding = align(inlineSize) - inlineSize;
  decoder.checkPadding(offset + inlineSize, padding);
  return decoded;
}
```







