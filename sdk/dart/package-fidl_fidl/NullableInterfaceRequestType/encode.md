


# encode method







- @override

void encode
([Encoder](../../package-fidl_fidl/Encoder-class.md) encoder, [InterfaceRequest](../../package-fidl_fidl/InterfaceRequest-class.md)&lt;T> value, int offset, int depth)

_<span class="feature override">override</span>_






## Implementation

```dart
@override
void encode(
    Encoder encoder, InterfaceRequest<T>? value, int offset, int depth) {
  final handle = value?.channel?.handle;
  _encodeHandle(
      encoder,
      handle == null
          ? null
          : HandleDisposition(ZX.HANDLE_OP_MOVE, handle, ZX.OBJ_TYPE_CHANNEL,
              ZX.DEFAULT_CHANNEL_RIGHTS),
      offset,
      true);
}
```







