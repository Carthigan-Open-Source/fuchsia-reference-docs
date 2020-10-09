
# readInt64 method


- @[override](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/override-constant.html)

[int](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/int-class.html) readInt64
([int](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/int-class.html) offset)


<p>Reads int64 from VMO.</p>

## Implementation

```dart
@override
int readInt64(int offset) => bytes.getInt64(offset, Endian.little);
```


