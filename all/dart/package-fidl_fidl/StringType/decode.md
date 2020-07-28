
# decode method


- @override

[String](https://api.dart.dev/dev/2.10.0-0.0.dev/dart-core/String-class.html) decode
([Decoder](../../package-fidl_fidl/Decoder-class.md) decoder, [int](https://api.dart.dev/dev/2.10.0-0.0.dev/dart-core/int-class.html) offset)
_override_


## Implementation

```dart
@override
String decode(Decoder decoder, int offset) {
  final int size = decoder.decodeUint64(offset);
  final int data = decoder.decodeUint64(offset + 8);
  validateEncoded(size, data);
  if (data == kAllocAbsent) {
    return null;
  }
  final Uint8List bytes =
      decoder.data.buffer.asUint8List(decoder.claimMemory(size), size);
  try {
    return const Utf8Decoder().convert(bytes, 0, size);
  } on FormatException {
    throw FidlError(&#39;Received a string with invalid UTF8: $bytes&#39;);
  }
}
```


