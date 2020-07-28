
# decodeArray method


- @override

[List](https://api.dart.dev/dev/2.10.0-0.0.dev/dart-core/List-class.html)&lt;[int](https://api.dart.dev/dev/2.10.0-0.0.dev/dart-core/int-class.html)> decodeArray
([Decoder](../../package-fidl_fidl/Decoder-class.md) decoder, [int](https://api.dart.dev/dev/2.10.0-0.0.dev/dart-core/int-class.html) count, [int](https://api.dart.dev/dev/2.10.0-0.0.dev/dart-core/int-class.html) offset)
_override_


## Implementation

```dart
@override
List&lt;int&gt; decodeArray(Decoder decoder, int count, int offset) {
  return decoder.data.buffer.asUint64List(offset, count);
}
```


