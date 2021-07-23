


# write method




    *[<Null safety>](https://dart.dev/null-safety)*



- @override

void write
(int offset, ByteData data)





<p>Writes to the "VMO".</p>



## Implementation

```dart
@override
void write(int offset, ByteData data) {
  bytes.buffer.asUint8List().setAll(offset,
      data.buffer.asUint8List(data.offsetInBytes, data.lengthInBytes));
}
```







