
# decodeMessage&lt;T> function

    *<Null safety>*


T decodeMessage
&lt;T>([IncomingMessage](../package-fidl_fidl/IncomingMessage-class.md) message, int inlineSize, [MemberType](../package-fidl_fidl/MemberType-class.md) typ)

<p>Decodes a FIDL message that contains a single parameter.</p>

## Implementation

```dart
T decodeMessage<T>(IncomingMessage message, int inlineSize, MemberType typ) {
  final Decoder decoder = Decoder(message)
    ..claimMemory(kMessageHeaderSize + inlineSize);
  T decoded = typ.decode(decoder, kMessageHeaderSize);
  decoder.claimMemoryComplete();
  _validateDecoding(decoder);
  return decoded;
}
```


