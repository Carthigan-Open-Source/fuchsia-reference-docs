
# encode method

    *<Null safety>*

- @override

void encode
([Encoder](../../package-fidl_fidl/Encoder-class.md) encoder, [InterfaceHandle](../../package-fidl_fidl/InterfaceHandle-class.md)&lt;T>? value, int offset, int depth)
_override_


## Implementation

```dart
@override
void encode(
        Encoder encoder, InterfaceHandle<T>? value, int offset, int depth) =>
    _encodeHandle(
        encoder, value == null ? null : value.channel?.handle, offset, true);
```


