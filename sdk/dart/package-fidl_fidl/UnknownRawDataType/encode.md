


# encode method







- @override

void encode
([Encoder](../../package-fidl_fidl/Encoder-class.md) encoder, [UnknownRawData](../../package-fidl_fidl/UnknownRawData-class.md) value, int offset, int depth)

_<span class="feature override">override</span>_






## Implementation

```dart
@override
void encode(Encoder encoder, UnknownRawData value, int offset, int depth) {
  _copyUint8(encoder.data, value.data, offset);
  for (int i = 0; i < value.handles.length; i++) {
    encoder.addHandleDisposition(HandleDisposition(ZX.HANDLE_OP_MOVE,
        value.handles[i], ZX.OBJ_TYPE_NONE, ZX.RIGHT_SAME_RIGHTS));
  }
}
```







