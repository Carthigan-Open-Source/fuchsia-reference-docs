
# encode method

    *<Null safety>*

- @override

void encode
([Encoder](../../package-fidl_fidl/Encoder-class.md) encoder, [UnknownRawData](../../package-fidl_fidl/UnknownRawData-class.md) value, int offset, int depth)
_override_


## Implementation

```dart
@override
void encode(Encoder encoder, UnknownRawData value, int offset, int depth) {
  _copyUint8(encoder.data, value.data, offset);
  for (int i = 0; i < value.handles.length; i++) {
    encoder.addHandle(value.handles[i]);
  }
}
```


