
# bytesAsUint8List method



[Uint8List](https://api.dart.dev/dev/2.10.0-0.0.dev/dart-typed_data/Uint8List-class.html) bytesAsUint8List
()



## Implementation

```dart
Uint8List bytesAsUint8List() =&gt;
    bytes.buffer.asUint8List(bytes.offsetInBytes, numBytes);
```


