
# encode method

    *<Null safety>*

- @override

void encode
([Encoder](../../package-fidl_fidl/Encoder-class.md) encoder, [Handle](../../zircon/Handle-class.md) value, int offset)
_override_


## Implementation

```dart
@override
void encode(Encoder encoder, Handle value, int offset) {
  _encodeHandle(encoder, value, offset, nullable);
}
```


