
# encode method

    *<Null safety>*

- @override

void encode
([Encoder](../../package-fidl_fidl/Encoder-class.md) encoder, T value, int base)
_override_


## Implementation

```dart
@override
void encode(Encoder encoder, T value, int base) {
  type.encode(encoder, value, base + offset);
}
```


