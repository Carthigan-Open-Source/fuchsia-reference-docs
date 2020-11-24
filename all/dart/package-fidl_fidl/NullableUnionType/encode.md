
# encode method

    *<Null safety>*

- @override

void encode
([Encoder](../../package-fidl_fidl/Encoder-class.md) encoder, T? value, int offset)
_override_


## Implementation

```dart
@override
void encode(Encoder encoder, T? value, int offset) {
  if (value == null) {
    encoder.encodeUint64(0, offset);
    _encodeEnvelopeAbsent(encoder, offset + 8);
  } else {
    _encodeUnion(encoder, value, offset, members, flexible, resource);
  }
}
```


