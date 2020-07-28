
# encode method


- @override

void encode
([Encoder](../../package-fidl_fidl/Encoder-class.md) encoder, [InterfaceRequest](../../package-fidl_fidl/InterfaceRequest-class.md)&lt;T> value, [int](https://api.dart.dev/dev/2.10.0-0.0.dev/dart-core/int-class.html) offset)
_override_


## Implementation

```dart
@override
void encode(Encoder encoder, InterfaceRequest&lt;T&gt; value, int offset) {
  _encodeHandle(encoder, value?.channel?.handle, offset, nullable);
}
```


