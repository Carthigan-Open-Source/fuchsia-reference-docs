


# encode method







- @override

void encode
([Encoder](../../package-fidl_fidl/Encoder-class.md) encoder, [Socket](../../zircon/Socket-class.md) value, int offset, int depth)

_<span class="feature inherited">inherited</span>_






## Implementation

```dart
@override
void encode(Encoder encoder, W value, int offset, int depth) =>
    _encodeHandle(encoder, _asHandleDisposition(value), offset, false);
```







