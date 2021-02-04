
# encode method

    *<Null safety>*

- @override

void encode
([Encoder](../../package-fidl_fidl/Encoder-class.md) encoder, int value, int offset, int depth)
_override_


## Implementation

```dart
@override
void encode(Encoder encoder, int value, int offset, int depth) {
  encoder.encodeUint16(value, offset);
}
```


