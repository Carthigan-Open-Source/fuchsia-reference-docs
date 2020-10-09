
# read method


- @[override](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/override-constant.html)

[ByteData](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-typed_data/ByteData-class.html) read
([int](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/int-class.html) offset, [int](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/int-class.html) size)


<p>Reads from the "VMO".</p>

## Implementation

```dart
@override
ByteData read(int offset, int size) {
  var reading = ByteData(size);
  reading.buffer
      .asUint8List()
      .setAll(0, bytes.buffer.asUint8List(offset, size));
  return reading;
}
```


