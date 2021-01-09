
# decodeMessage&lt;T> function

    *<Null safety>*


T decodeMessage
&lt;T>([Message](../package-fidl_fidl/Message-class.md) message, int inlineSize, [MemberType](../package-fidl_fidl/MemberType-class.md) typ)

<p>Decodes a single FIDL message.  Most messages can be decoded using this
entry point.  Such a messages generally take the form of header bytes
followed immediately by the encoded message bytes.</p>

## Implementation

```dart
T decodeMessage<T>(Message message, int inlineSize, MemberType typ) {
  final Decoder decoder = Decoder(message)
    ..claimMemory(kMessageHeaderSize + inlineSize);
  T decoded = typ.decode(decoder, kMessageHeaderSize);
  decoder.claimMemoryComplete();
  _validateDecoding(decoder);
  return decoded;
}
```


