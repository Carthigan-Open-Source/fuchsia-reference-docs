
# encodeArray method


- @override

void encodeArray
([Encoder](../../package-fidl_fidl/Encoder-class.md) encoder, [List](https://api.dart.dev/dev/2.10.0-0.0.dev/dart-core/List-class.html)&lt;[int](https://api.dart.dev/dev/2.10.0-0.0.dev/dart-core/int-class.html)> value, [int](https://api.dart.dev/dev/2.10.0-0.0.dev/dart-core/int-class.html) offset)
_override_


## Implementation

```dart
@override
void encodeArray(Encoder encoder, List&lt;int&gt; value, int offset) {
  _copyUint32(encoder.data, value, offset);
}
```


