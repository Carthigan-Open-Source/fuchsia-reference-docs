
# write method


- @override

void write
([int](https://api.dart.dev/dev/2.10.0-79.0.dev/dart-core/int-class.html) offset, [ByteData](https://api.dart.dev/dev/2.10.0-79.0.dev/dart-typed_data/ByteData-class.html) data)


<p>Writes to the "VMO".</p>

## Implementation

```dart
@override
void write(int offset, ByteData data) {
  bytes.buffer.asUint8List().setAll(offset,
      data.buffer.asUint8List(data.offsetInBytes, data.lengthInBytes));
}
```


