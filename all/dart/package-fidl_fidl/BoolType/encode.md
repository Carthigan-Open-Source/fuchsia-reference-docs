
# encode method

    *<Null safety>*

- @override

void encode
([Encoder](../../package-fidl_fidl/Encoder-class.md) encoder, bool value, int offset)
_override_


## Implementation

```dart
@override
void encode(Encoder encoder, bool value, int offset) {
  encoder.encodeBool(value, offset);
}
```


