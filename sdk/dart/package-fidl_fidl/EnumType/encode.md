
# encode method

    *<Null safety>*

- @override

void encode
([Encoder](../../package-fidl_fidl/Encoder-class.md) encoder, T value, int offset)
_override_


## Implementation

```dart
@override
void encode(Encoder encoder, T value, int offset) {
  if (value == null) _throwIfNotNullable(false);
  type.encode(encoder, value.$value, offset);
}
```


