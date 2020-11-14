
# encode method

    *<Null safety>*

- @override

void encode
([Encoder](../../package-fidl_fidl/Encoder-class.md) encoder, [Vmo](../../zircon/Vmo-class.md)? value, int offset)
_inherited_


## Implementation

```dart
@override
void encode(Encoder encoder, W? value, int offset) => _encodeHandle(
    encoder, value == null ? null : _base.unwrap(value), offset, true);
```


