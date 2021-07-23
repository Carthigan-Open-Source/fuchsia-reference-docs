


# decode method







- @override

T decode
([Decoder](../../package-fidl_fidl/Decoder-class.md) decoder, int offset, int depth)

_override_






## Implementation

```dart
@override
T? decode(Decoder decoder, int offset, int depth) {
  final int data = decoder.decodeUint64(offset);
  validateEncoded(data);
  if (data == kAllocAbsent) {
    return null;
  }
  T? decoded = element.decode(
      decoder,
      decoder.claimMemory(element.inlineSize(decoder.wireFormat), depth),
      depth + 1);
  return decoded;
}
```







