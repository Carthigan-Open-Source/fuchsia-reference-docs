
# encode method


- @override

void encode
([Encoder](../../package-fidl_fidl/Encoder-class.md) encoder, T value, [int](https://api.dart.dev/dev/2.10.0-79.0.dev/dart-core/int-class.html) base)
_override_


## Implementation

```dart
@override
void encode(Encoder encoder, T value, int base) {
  type.encode(encoder, value, base + offset);
}
```


