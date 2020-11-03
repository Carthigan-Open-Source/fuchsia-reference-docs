
# decode method

    *<Null safety>*

- @override

T decode
([Decoder](../../package-fidl_fidl/Decoder-class.md) decoder, int offset)
_override_


## Implementation

```dart
@override
T decode(Decoder decoder, int offset) {
  final int count = decoder.decodeUint64(offset);
  final int data = decoder.decodeUint64(offset + 8);
  validateEncoded(count, data);
  if (data == kAllocAbsent) {
    return null;
  }
  final int base =
      decoder.claimMemory(count * element.decodingInlineSize(decoder));
  return element.decodeArray(decoder, count, base);
}
```


