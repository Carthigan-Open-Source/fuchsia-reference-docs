
# encode method


- @override

void encode
([Encoder](../../package-fidl_fidl/Encoder-class.md) encoder, [UnknownRawData](../../package-fidl_fidl/UnknownRawData-class.md) value, [int](https://api.dart.dev/dev/2.10.0-0.0.dev/dart-core/int-class.html) offset)
_override_


## Implementation

```dart
@override
void encode(Encoder encoder, UnknownRawData value, int offset) {
  _copyUint8(encoder.data, value.data, offset);
  for (int i = 0; i &lt; value.handles.length; i++) {
    encoder.addHandle(value.handles[i]);
  }
}
```


