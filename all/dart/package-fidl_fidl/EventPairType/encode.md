
# encode method

    *<Null safety>*

- @override

void encode
([Encoder](../../package-fidl_fidl/Encoder-class.md) encoder, [EventPair](../../zircon/EventPair-class.md) value, int offset)
_override_


## Implementation

```dart
@override
void encode(Encoder encoder, EventPair value, int offset) {
  _encodeHandle(encoder, value?.handle, offset, nullable);
}
```


