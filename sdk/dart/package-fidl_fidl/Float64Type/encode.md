
# encode method

    *<Null safety>*

- @override

void encode
([Encoder](../../package-fidl_fidl/Encoder-class.md) encoder, double value, int offset)
_override_


## Implementation

```dart
@override
void encode(Encoder encoder, double value, int offset) {
  encoder.encodeFloat64(value, offset);
}
```


