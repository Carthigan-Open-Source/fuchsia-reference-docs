
# write method


- @[override](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/override-constant.html)

void write
([int](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/int-class.html) offset, [ByteData](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-typed_data/ByteData-class.html) data)


<p>Writes to the "VMO".</p>

## Implementation

```dart
@override
void write(int offset, ByteData data) {
  bytes.buffer.asUint8List().setAll(offset,
      data.buffer.asUint8List(data.offsetInBytes, data.lengthInBytes));
}
```


