
# encode method

    *<Null safety>*

- @override

void encode
([Encoder](../../package-fidl_fidl/Encoder-class.md) encoder, double value, int offset, int depth)
_override_


## Implementation

```dart
@override
void encode(Encoder encoder, double value, int offset, int depth) {
  encoder.encodeFloat32(value, offset);
}
```


