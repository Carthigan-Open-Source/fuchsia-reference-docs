


# encode method








void encode
([Encoder](../../package-fidl_fidl/Encoder-class.md) encoder, T value, int base, int depth)








## Implementation

```dart
void encode(Encoder encoder, T value, int base, int depth) {
  switch (encoder.wireFormat) {
    case WireFormat.v1:
      type.encode(encoder, value, base + offsetV1, depth);
      break;
    case WireFormat.v2:
      type.encode(encoder, value, base + offsetV2, depth);
      break;
    default:
      throw FidlError('unknown wire format');
  }
}
```







