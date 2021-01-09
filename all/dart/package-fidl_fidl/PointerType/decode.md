
# decode method

    *<Null safety>*

- @override

T? decode
([Decoder](../../package-fidl_fidl/Decoder-class.md) decoder, int offset)
_override_


## Implementation

```dart
@override
T? decode(Decoder decoder, int offset) {
  final int data = decoder.decodeUint64(offset);
  validateEncoded(data);
  if (data == kAllocAbsent) {
    return null;
  }
  T? decoded = element.decode(
      decoder, decoder.claimMemory(element.decodingInlineSize()));
  decoder.claimMemoryComplete();
  return decoded;
}
```


