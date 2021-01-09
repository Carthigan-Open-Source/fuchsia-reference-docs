
# decodeMessageWithCallback&lt;A> function

    *<Null safety>*


A decodeMessageWithCallback
&lt;A>([Message](../package-fidl_fidl/Message-class.md) message, int inlineSize, A f([Decoder](../package-fidl_fidl/Decoder-class.md) decoder))

<p>Decodes a FIDL message with multiple parameters.  Such messages generally
take the form of header bytes followed by the encoded bytes of each
parameter in turn.  The generated bindings should then wrap the resulting
parameter types into a single "Async___Class" inside the callback function.</p>

## Implementation

```dart
A decodeMessageWithCallback<A>(
    Message message, int inlineSize, A Function(Decoder decoder) f) {
  final Decoder decoder = Decoder(message)
    ..claimMemory(kMessageHeaderSize + inlineSize);
  A out = f(decoder);
  decoder.claimMemoryComplete();
  _validateDecoding(decoder);
  return out;
}
```


