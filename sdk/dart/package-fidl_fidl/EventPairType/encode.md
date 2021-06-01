
# encode method

    *<Null safety>*

- @override

void encode
([Encoder](../../package-fidl_fidl/Encoder-class.md) encoder, [EventPair](../../zircon/EventPair-class.md) value, int offset, int depth)
_inherited_


## Implementation

```dart
@override
void encode(Encoder encoder, W value, int offset, int depth) =>
    _encodeHandle(encoder, _asHandleDisposition(value), offset, false);
```


