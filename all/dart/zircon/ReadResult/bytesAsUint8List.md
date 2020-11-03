
# bytesAsUint8List method

    *<Null safety>*


Uint8List bytesAsUint8List
()



## Implementation

```dart
Uint8List bytesAsUint8List() =>
    bytes.buffer.asUint8List(bytes.offsetInBytes, numBytes);
```


