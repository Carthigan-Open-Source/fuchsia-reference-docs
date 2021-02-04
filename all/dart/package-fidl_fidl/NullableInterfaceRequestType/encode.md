
# encode method

    *<Null safety>*

- @override

void encode
([Encoder](../../package-fidl_fidl/Encoder-class.md) encoder, [InterfaceRequest](../../package-fidl_fidl/InterfaceRequest-class.md)&lt;T>? value, int offset, int depth)
_override_


## Implementation

```dart
@override
void encode(
        Encoder encoder, InterfaceRequest<T>? value, int offset, int depth) =>
    _encodeHandle(
        encoder, value == null ? null : value.channel?.handle, offset, true);
```


