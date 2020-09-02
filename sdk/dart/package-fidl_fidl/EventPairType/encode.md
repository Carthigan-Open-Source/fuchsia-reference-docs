
# encode method


- @override

void encode
([Encoder](../../package-fidl_fidl/Encoder-class.md) encoder, [EventPair](../../zircon/EventPair-class.md) value, [int](https://api.dart.dev/dev/2.10.0-79.0.dev/dart-core/int-class.html) offset)
_override_


## Implementation

```dart
@override
void encode(Encoder encoder, EventPair value, int offset) {
  _encodeHandle(encoder, value?.handle, offset, nullable);
}
```


