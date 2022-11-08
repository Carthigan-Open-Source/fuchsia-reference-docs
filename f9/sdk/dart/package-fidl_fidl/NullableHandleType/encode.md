


# encode method







- @override

void encode
([Encoder](../../package-fidl_fidl/Encoder-class.md) encoder, W value, int offset, int depth)

_<span class="feature override">override</span>_






## Implementation

```dart
@override
void encode(Encoder encoder, W? value, int offset, int depth) =>
    _encodeHandle(
        encoder,
        value == null ? null : _base._asHandleDisposition(value),
        offset,
        true);
```







