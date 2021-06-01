
# encode method

    *<Null safety>*

- @override

void encode
([Encoder](../../package-fidl_fidl/Encoder-class.md) encoder, W? value, int offset, int depth)
_override_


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


