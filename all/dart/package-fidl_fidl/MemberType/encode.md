
# encode method

    *<Null safety>*


void encode
([Encoder](../../package-fidl_fidl/Encoder-class.md) encoder, T value, int base)



## Implementation

```dart
void encode(Encoder encoder, T value, int base) {
  type.encode(encoder, value, base + offset);
}
```


